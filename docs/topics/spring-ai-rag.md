# Build a RAG Example with Spring AI

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

This walkthrough builds a small Spring Boot API that loads a handbook, indexes its text, retrieves relevant passages for each question, and asks a chat model to answer from that context. It demonstrates the application flow, not a production-ready deployment.

> **Version note:** The examples follow the current Spring AI 2.1 reference, which requires Java 17+ and Spring Boot 4.2.x. Spring AI APIs and starter names can change; check the linked setup guide when using a different release. Keep all Spring AI dependencies on one BOM-managed version.

## Example project layout

```text
handbook-rag/
├── pom.xml
└── src/main/
    ├── java/com/example/rag/
    │   ├── HandbookRagApplication.java
    │   ├── RagConfiguration.java
    │   └── HandbookController.java
    └── resources/
        ├── application.properties
        └── handbook.txt
```

Generate a Spring Boot project with Spring Web and add the Spring AI dependencies below. The Boot parent version is managed by your Spring Boot project; the Spring AI BOM manages Spring AI versions.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>2.1.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-model-openai</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-vector-store-advisor</artifactId>
    </dependency>
</dependencies>
```

The chat model and embedding model both use the configured provider in this example. For a different provider, replace the model starter and follow that provider's configuration. Never commit API keys.

## Configure the model

Set the key outside source control, then reference it from `src/main/resources/application.properties`:

```properties
spring.application.name=handbook-rag
spring.ai.openai.api-key=${OPENAI_API_KEY}
```

PowerShell session setup:

```powershell
$env:OPENAI_API_KEY = "your-api-key"
```

Use your provider's documented chat and embedding model names when changing defaults. The embedding model used to index documents must remain compatible with the model used for query embeddings; changing embedding models usually requires re-embedding the corpus.

`HandbookRagApplication.java`:

```java
package com.example.rag;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class HandbookRagApplication {

    public static void main(String[] args) {
        SpringApplication.run(HandbookRagApplication.class, args);
    }
}
```

## Create the vector store and index a handbook

For a compact demo, Spring AI's `SimpleVectorStore` avoids extra database setup. It is an in-memory demonstration store: data is lost when the process stops, and it is not the appropriate store for a durable multi-user deployment.

`RagConfiguration.java`:

```java
package com.example.rag;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.document.Document;
import org.springframework.ai.reader.TextReader;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.SimpleVectorStore;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.Resource;

import java.util.List;

@Configuration
class RagConfiguration {

    @Bean
    VectorStore vectorStore(EmbeddingModel embeddingModel) {
        return SimpleVectorStore.builder(embeddingModel).build();
    }

    @Bean
    ApplicationRunner indexHandbook(
            VectorStore vectorStore,
            @Value("classpath:handbook.txt") Resource handbook) {
        return args -> {
            List<Document> documents =
                    new TextReader(handbook).read();
            List<Document> chunks =
                    TokenTextSplitter.builder().build().apply(documents);
            vectorStore.add(chunks);
        };
    }
}
```

Put a few paragraphs of your own non-sensitive text in `src/main/resources/handbook.txt`. The reader creates documents, the splitter turns them into smaller passages, and adding them to the vector store generates and stores embeddings. This sample indexes the file at each application start; a larger system should use an explicit ingestion job with stable IDs, update/delete handling, and progress/error tracking.

## Add the question-answer endpoint

`HandbookController.java`:

```java
package com.example.rag;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.vectorstore.QuestionAnswerAdvisor;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
class HandbookController {

    private final ChatClient chatClient;

    HandbookController(ChatClient.Builder chatClientBuilder, VectorStore vectorStore) {
        QuestionAnswerAdvisor ragAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
                .searchRequest(SearchRequest.builder().topK(4).build())
                .build();
        this.chatClient = chatClientBuilder
                .defaultAdvisors(ragAdvisor)
                .build();
    }

    @GetMapping("/ask")
    String ask(@RequestParam String question) {
        return chatClient.prompt()
                .system("Answer using the supplied handbook context. "
                        + "If it does not contain the answer, say you do not know.")
                .user(question)
                .call()
                .content();
    }
}
```

`QuestionAnswerAdvisor` searches the vector store for each request and adds retrieved passages to the prompt. `topK(4)` is only a starting point; tune retrieval using representative questions. The system instruction is useful guidance, not a security boundary or a correctness guarantee.

## Run and try it

Add a short, clearly factual handbook text, set `OPENAI_API_KEY`, and run with the Maven Wrapper:

```powershell
.\mvnw.cmd spring-boot:run
```

Ask a question grounded in the file from another PowerShell window:

```powershell
Invoke-RestMethod "http://localhost:8080/ask?question=What%20does%20the%20handbook%20say%3F"
```

Try a question whose answer is absent. Check whether the application abstains instead of inventing an answer. Also test malformed, very long, and repeated requests, and verify that logs do not reveal keys or private document content.

## Move from demo to a real project

1. **Use a persistent vector store.** Replace `SimpleVectorStore` with a Spring AI integration such as PGVector. Add the matching Spring AI vector-store starter, PostgreSQL driver, database configuration, and an intentional schema migration/initialization strategy. Set the vector dimension to match the selected embedding model.
2. **Make ingestion repeatable.** Keep source ID, version, tenant/access metadata, and content hash. Upsert changed chunks and remove obsolete chunks; avoid duplicating the full corpus on every service restart.
3. **Enforce access before generation.** Derive tenant and permission filters from the authenticated principal on the server. Apply them to retrieval; never trust a client-supplied filter or rely on the prompt to keep unauthorized data private.
4. **Return verifiable citations deliberately.** The simple `.content()` call returns answer text only. Spring AI exposes retrieved documents in the `ChatResponse` metadata for the RAG advisor; inspect that metadata and map document IDs to approved source references before returning citations. Do not claim a citation proves the answer is supported.
5. **Add operational controls.** Validate and bound request size, set provider timeouts and concurrency limits, handle empty retrieval/provider failures, redact sensitive logs, monitor latency/cost, and evaluate retrieval and answer quality on a reviewed test set.
6. **Protect against hostile content.** Treat user questions and retrieved documents as untrusted. Retrieved text can contain prompt-injection attempts; do not allow it to bypass authorization or independently authorize tool calls.

## Spring AI concepts used

| API | Role in this example |
|---|---|
| `ChatClient` | Fluent interface for building and sending a model request. |
| `EmbeddingModel` | Converts source passages and queries to vectors. |
| `VectorStore` | Stores document chunks and performs similarity retrieval. |
| `TokenTextSplitter` | Splits source documents into passages suitable for retrieval. |
| `QuestionAnswerAdvisor` | Retrieves relevant context and augments the model request. |

## References

- [Spring AI: Chat with Your Documents](https://docs.spring.io/spring-ai/reference/tutorials/rag.html)
- [Spring AI: Retrieval-Augmented Generation and advisors](https://docs.spring.io/spring-ai/reference/rag/index.html)
- [Spring AI: Project setup and dependency management](https://docs.spring.io/spring-ai/reference/get-started/project-setup.html)
- [Spring AI: PGVector integration](https://docs.spring.io/spring-ai/reference/integrations/vector-stores/pgvector.html)
- [Spring AI: ChatClient API](https://docs.spring.io/spring-ai/reference/chatclient/index.html)

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
