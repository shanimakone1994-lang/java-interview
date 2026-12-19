# JPA and Hibernate

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is JPA?

JPA is a specification for object-relational mapping. Hibernate is a common implementation.

## 2. What is the persistence context?

It is the managed set of entities for an entity manager and unit of work. It supports identity map behavior, dirty checking, and automatic flush decisions.

## 3. What is the N+1 problem?

A query loads a collection of roots and then one query per root loads a relation. Fix by join fetch, entity graphs, batch fetching, or projection, depending on the use case.

## 4. What is lazy versus eager loading?

Lazy loading fetches a relation on demand. Eager loading fetches it with the owner. Lazy loading is often safer for query scope but can fail after a transaction closes.

## 5. What are entity states?

New, managed, detached, removed, and perhaps read-only variants describe whether JPA tracks an object and where it belongs to a persistence context.

## 6. What is dirty checking?

The persistence context compares managed entity state with its snapshot and emits updates during flush.

## 7. What is optimistic locking?

A version or timestamp detects concurrent updates and rejects stale writes. It reduces lock duration and can raise conflict exceptions for callers to resolve or retry.

## 8. What is pessimistic locking?

The database locks rows until the transaction completes. It is appropriate for operations that cannot safely merge but can reduce throughput and increase deadlock risk.

## 9. Why can bidirectional relationships cause recursion?

Each side serializes or maps the other indefinitely. Use DTO views, `@JsonManagedReference`/`@JsonBackReference` with care, or Jackson views and inspect the domain model.

**Follow-up:** Which projection would you choose to avoid loading a complex entity graph for a list API?

## 10. What are JPA cascade types?

Cascade means JPA propagates an entity operation from the owning/annotated entity to related entities. Cascade belongs on the relationship declaration, and it does not perform a database foreign-key cascade unless the provider/schema is separately configured.

| Cascade type | Propagated operation | Typical use | Caution |
|---|---|---|---|
| `CascadeType.PERSIST` | Propagates `persist()` | Save a new parent and its new child graph | Add only when child entities are created with the parent |
| `CascadeType.MERGE` | Propagates `merge()` | Merge a detached parent and changed children | Can unintentionally merge a large or reused object graph |
| `CascadeType.REMOVE` | Propagates `remove()` | Delete a parent and its owned children | Review database constraints and avoid cascading shared entities |
| `CascadeType.DETACH` | Propagates `detach()` | Detach an entire relation graph | Less common than explicit entity lifecycle boundaries |
| `CascadeType.REFRESH` | Propagates `refresh()` | Reload the graph from the database | Rare in application code; avoid broad refresh graphs |
| `CascadeType.REPLICATE` | Propagates Hibernate replicate operation | Provider-specific replication behavior | Hibernate-specific and uncommon |
| `CascadeType.LOCK` | Propagates an entity lock | Lock the annotated graph | Provider behavior and lock scope require testing |
| `CascadeType.ALL` | All standard cascade operations | Only for a strong parent-child ownership relation | May also cascade DELETE; not a default or universal choice |

```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL,
           orphanRemoval = true)
private List<OrderItem> items = new ArrayList<>();
```

Here, cascade is appropriate because an order owns its order items. `orphanRemoval = true` means removing an item from the managed collection may delete that item. It is not the same as `CascadeType.REMOVE`; orphan removal applies to items that become disconnected from their parent collection.

Prefer explicit repository operations for shared entities. For example, do not use cascade on `Customer -> Address` unless the address belongs exclusively to the customer, and do not cascade `REMOVE` across a many-to-many relationship.

## 11. What is a `@OneToOne` relationship?

A one-to-one relationship has at most one related entity on each side. The owning side contains the foreign key, or a join table can represent the relation. The non-owning side uses `mappedBy`.

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne(mappedBy = "user", cascade = CascadeType.ALL,
              orphanRemoval = true,
              fetch = FetchType.LAZY)
    private UserProfile profile;

    public void assignProfile(UserProfile profile) {
        this.profile = profile;
        profile.setUser(this);
    }
}

@Entity
@Table(name = "user_profiles")
public class UserProfile {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id", nullable = false, unique = true)
    private User user;

    public void setUser(User user) {
        this.user = user;
    }
}
```

Use `optional`, `nullable`, `unique`, and database constraints consistently. `mappedBy` is not an optional or lazy-loading hint; it declares which side has no foreign-key mapping and owns the association.

## 12. What is a `@OneToMany` relationship?

A one-to-many relationship describes a parent with a collection of owned or referenced children. In JPA, `@ManyToOne` is usually the owning side, and `@OneToMany(mappedBy = "...")` defines the inverse side.

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL,
               orphanRemoval = true,
               fetch = FetchType.LAZY)
    private List<OrderItem> items = new ArrayList<>();

    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }

    public void removeItem(OrderItem item) {
        items.remove(item);
        item.setOrder(null);
    }
}

@Entity
@Table(name = "order_items")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    public void setOrder(Order order) {
        this.order = order;
    }
}
```

Maintain both sides of a bidirectional relationship consistently. The foreign key is written from the `@ManyToOne` side even if application code changes only the collection on the `@OneToMany` side.

Avoid `CascadeType.REMOVE` on large collections unless deletion is intentional. For a large list, loading the entire collection can consume memory and N+1 or batch issues can affect performance; use a repository query and pagination for list APIs.

## 13. What is a `@ManyToMany` relationship?

A many-to-many relationship is represented by a join table containing the foreign keys for both entities. A bidirectional mapping must have one owner and one `mappedBy` side.

```java
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToMany
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses = new HashSet<>();

    public void enroll(Course course) {
        courses.add(course);
        course.getStudents().add(this);
    }
}

@Entity
@Table(name = "courses")
public class Course {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();

    public Set<Student> getStudents() {
        return students;
    }
}
```

Use `Set` for most many-to-many collections to avoid duplicate join-table entries and ambiguous collection behavior. Do not set `CascadeType.REMOVE` or `CascadeType.ALL` by default: removing a course should usually remove its join records, not delete every student. Similarly, removing a student should not delete courses shared with other students.

Use `CascadeType.PERSIST` or `MERGE` only when both entities share a lifecycle and JPA behavior is verified. If the join table contains extra data or its own behavior matters, replace the direct many-to-many mapping with an explicit join entity such as `StudentCourse`.

## 14. Which cascade and fetch combination is safest?

There is no single universal combination. Start with `FetchType.LAZY` and explicit repository operations, then add cascade only for a demonstrated parent-owned relationship.

| Relationship | Common direction | Recommended cascade starting point |
|---|---|---|
| `@OneToOne` | One side owns foreign key; inverse uses `mappedBy` | `PERSIST` or `ALL` plus `orphanRemoval` only for true exclusive ownership |
| `@OneToMany` | Many-side owns foreign key with `@ManyToOne` | `PERSIST`, `MERGE`, or `ALL` depending on lifecycle; `orphanRemoval` for exclusive children |
| `@ManyToMany` | One side owns join table; inverse uses `mappedBy` | Usually no cascade on `REMOVE`; add `PERSIST`/`MERGE` only when needed |

### Cascade interview follow-ups

- A `REMOVE` cascade deletes children or connected records only through JPA and the association graph; it does not automatically replace database foreign-key constraints.
- `orphanRemoval` does not remove a related entity merely because it is detached; it applies when JPA detects it as orphaned from an owned collection or one-to-one relation.
- Cascade can cause a large hidden graph to be persisted or deleted.
- The owning side controls foreign-key updates and many-to-many join-table writes.
- Lazy loading requires an active persistence context; detached entities should not trigger repository-independent traversal.
- Hash-based collections should use stable entity keys. Do not rely on mutable generated IDs or mutable fields as hash keys.

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
