# Select statement

The `select` statement is one of Go's most interesting language features. It is closely related to **concurrency and communication between goroutines**.

Unlike `switch`, which evaluates values and executes a matching case, `select` waits for communication operations (usually through channels) and executes whichever operation becomes ready first.

Let's break it down.

## **1. First, understand what a Go channel is**

Before understanding `select`, you need to understand channels.

A channel is a communication mechanism that allows goroutines to exchange data.

For example:

```go
ch := make(chan string)
```

This creates a channel that can carry strings.

You can send data into a channel using the `<-` operator:

```go
ch <- "Hello"
```

And receive data from it:

```go
message := <-ch
```

The direction of the arrow matters:

```go
ch <- message  // Send message into channel

message := <-ch // Receive message from channel
```

An important characteristic of channels is that **unbuffered channel operations block until the other side is ready**.

For example:

```go
ch := make(chan string)

ch <- "Hello"
```

This code blocks because nobody is receiving the message.

Similarly:

```go
message := <-ch
```

This blocks because nobody is sending a message.

This blocking behavior is particularly important when understanding `select`.

## **2. What does&#x20;**`select`**&#x20;do?**

A `select` statement lets a goroutine wait for multiple channel operations simultaneously.

Consider:

```go
select {
    case message := <-messages:
        fmt.Println(message)

    case err := <-errors:
        fmt.Println(err)
}
```

Imagine you have two channels:

- `messages`: receives regular messages.
- `errors`: receives errors.

The `select` statement waits until at least one of these channel operations becomes ready.

There are two possible outcomes:

**Scenario A: A message arrives first.**

```go
message := <-messages
```

The first case becomes ready, so Go executes:

```go
fmt.Println(message)
```

**Scenario B: An error arrives first.**

```go
err := <-errors
```

The second case becomes ready, so Go executes:

```go
fmt.Println(err)
```

The important thing is that Go doesn't execute both cases. It executes exactly one case per execution of the `select` statement.

If multiple cases are ready simultaneously, Go chooses one pseudo-randomly.

If none of the cases are ready, the goroutine blocks until one becomes ready.

This is essentially what `select` is designed for: waiting for multiple possible communication events.

## **3. Understanding your original example**

Now let's revisit your code:

```go
select {
case err := <-serverErrors:
    return err

case <-ctx.Done():
    log.Println("Shutting down server...")
}
```

There are two things happening here.

### **First case: Server error**

```go
case err := <-serverErrors:
    return err
```

Your application is waiting to receive an error from the `serverErrors` channel.

If another goroutine sends an error into that channel:

```go
serverErrors <- err
```

The first case becomes ready.

Go receives the error, assigns it to `err`, and executes:

```go
return err
```

This means the function returns the server error.

### **Second case: Context cancellation**

```go
case <-ctx.Done():
    log.Println("Shutting down server...")
```

This one is particularly interesting.

In Go, a context provides a mechanism for communicating cancellation signals across goroutines.

Calling:

```go
cancel()
```

on a cancellable context closes its `Done()` channel.

Therefore:

```go
<-ctx.Done()
```

becomes ready when the context is cancelled (or its deadline expires).

Notice that we aren't assigning anything to a variable:

```
case <-ctx.Done():
```

That's because we don't actually need to receive any meaningful data.

We only care about the fact that the channel has been closed.

When that happens, Go executes:

```
log.Println("Shutting down server...")
```

### **Putting everything together**

Your code is effectively saying:

> Wait until either the HTTP server encounters an error or the application receives a shutdown signal. If the server encounters an error, return it. If the context is cancelled, log that the server is shutting down.

This is a very common pattern in production Go applications.

## **4. What if multiple cases are ready?**

Suppose both channels are ready:

```go
select {
case err := <-serverErrors:
    return err

case <-ctx.Done():
    log.Println("Shutting down server...")
}
```

Go doesn't guarantee that the first case will execute just because it appears first.

Instead, if multiple cases are ready, Go selects one pseudo-randomly.

This is important because `select` is not equivalent to an `if/else` statement.

## **5. The&#x20;**`default`**&#x20;case**

There is another interesting feature of `select`: the `default` case.

Consider:

```go
select {
case message := <-messages:
    fmt.Println(message)

default:
    fmt.Println("No messages available")
}
```

If a message is available, Go receives it.

Otherwise, it immediately executes `default`.

**The important difference:** Without `default`, the goroutine blocks until a channel operation becomes ready. With `default`, it doesn't block.

This is useful when you want to check whether a channel has something available without waiting.

For example:

```
select {
case message := <-messages:
    fmt.Println("Received:", message)

default:
    fmt.Println("Nothing to receive right now")
}
```

## **6.&#x20;**`select`**&#x20;vs.&#x20;**`switch`

Although their syntax looks similar, they serve fundamentally different purposes.

| Feature                 | `switch`                    | `select`                                           |
| ----------------------- | --------------------------- | -------------------------------------------------- |
| Purpose                 | Conditional branching       | Channel communication                              |
| Evaluates               | Expressions and values      | Channel operations                                 |
| Waits for something?    | No                          | Yes, if no case is ready                           |
| Multiple matching cases | First matching case         | One ready case, chosen pseudo-randomly if multiple |
| `default`               | Executes if no case matches | Executes if no channel operation is ready          |

Your second example:

```
switch pgErr.ConstraintName {
case "users_username_key":
    return domain.ErrDuplicateUsername
}
```

This is ordinary conditional branching. It checks the value of `pgErr.ConstraintName`.

Your first example:

```go
select {
case err := <-serverErrors:
    return err

case <-ctx.Done():
    log.Println("Shutting down server...")
}
```

This is concurrent communication. It waits for one of several channel operations to become ready.

## **7. One more important detail:&#x20;**`select`**&#x20;is commonly used with&#x20;**`for`

You'll frequently encounter this pattern in Go:

```go
for {
    select {
    case message := <-messages:
        fmt.Println("Received:", message)

    case <-ctx.Done():
        fmt.Println("Stopping goroutine...")
        return
    }
}
```

Here, the goroutine continuously waits for messages but can also stop whenever the context is cancelled.

Without the `for` loop, the `select` would execute only once.

This pattern is particularly useful for:

- Background workers.
- Graceful HTTP server shutdown.
- Message processing.
- WebSocket connections.
- Goroutines that need cancellation.
- Concurrent tasks that listen to multiple channels.

**The mental model I'd recommend:** Think of `switch` as asking _"Which condition is true?"_, whereas `select` asks _"Which channel operation is ready?"_

Once you understand that distinction, Go's `select` syntax becomes much easier to recognize and understand in real-world backend development.

# Background jobs

In Go, background jobs are implemented in much the same way as in Node.js, but the Go ecosystem offers several different approaches depending on what kind of job you need.

If you're familiar with **BullMQ**, you'll find that Go has libraries with very similar responsibilities, including:

- **Asynq** – Redis-backed task queue, probably the closest conceptual equivalent to BullMQ.
- **River** – PostgreSQL-backed job queue, particularly interesting if your application already uses PostgreSQL.
- **robfig/cron** – Cron-based scheduling for recurring jobs.
- **Go standard library (**`time`**)** – For simple periodic background tasks without an external queue.

Let's look at how these approaches fit into a Go REST API architecture.

## **1. First, understand the different concepts**

There are three related but distinct concepts in background processing:

| Concept   | Responsibility                   | Example                    |
| --------- | -------------------------------- | -------------------------- |
| Scheduler | Determines when a job should run | Run every day at midnight  |
| Job queue | Stores and distributes jobs      | Process 500 pending emails |
| Worker    | Executes jobs                    | Send an email              |

BullMQ combines several of these capabilities.

For example, imagine you're building a REST API with Gin and PostgreSQL:

1. A user registers.
2. Your API creates a user record.
3. Your application schedules a welcome email.
4. A background worker picks up the task.
5. The worker sends the email without making the API request wait.

This is the same architectural pattern you'd use with BullMQ in Node.js.

## **2. Using Go's standard library:&#x20;**`time`

For simple recurring jobs, you don't necessarily need an external library.

Go provides `time.Ticker`, which allows you to execute code periodically.

```
package main

import (
    "log"
    "time"
)

func main() {
    ticker := time.NewTicker(10 * time.Second)
    defer ticker.Stop()

    for {
        <-ticker.C

        log.Println("Background job executed!")
    }
}
```

Here:

- `time.NewTicker()` creates a ticker that sends a signal every 10 seconds.
- `ticker.C` is a channel.
- `<-ticker.C` receives a value from that channel.
- Whenever a value arrives, the code executes.

This is a very Go-like approach because it uses goroutines and channels for concurrency.

You can also run the job in a separate goroutine:

```
func main() {
    go startBackgroundJob()

    // Start your HTTP server here.
}

func startBackgroundJob() {
    ticker := time.NewTicker(10 * time.Second)
    defer ticker.Stop()

    for range ticker.C {
        log.Println("Background job executed!")
    }
}
```

**However, there is an important limitation:** this job exists only in your application's memory.

If your application restarts, the ticker stops. There is no persistent job storage, retry mechanism, or distributed worker management.

This approach is suitable for simple maintenance tasks, not necessarily for business-critical background processing.

## **3. Using Asynq: the BullMQ equivalent**

Recommended for BullMQ-like workflows

**Asynq** is a distributed task queue for Go that uses Redis as its message broker.

It provides:

- Immediate task execution (asynchronous).
- Delayed task execution.
- Scheduled and periodic tasks.
- Automatic retries with configurable limits.
- Priority queues.
- Concurrent workers.
- Task timeouts.
- Failed-task management.
- Queue monitoring.

These are very similar to the capabilities you might already know from BullMQ.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub+1

### **How Asynq works**

**Gin REST API**

Receives HTTP requests and creates tasks

Enqueue task

**Redis**

Stores pending, scheduled and retryable tasks

**Asynq Worker**

Email handler

Image handler

Processes tasks concurrently

The important architectural distinction is that your API and your workers don't have to run in the same process.

You can have:

- One Gin API application.
- One or more independent worker applications.
- One Redis instance shared by them.

### **Step 1: Install Asynq**

```
go get github.com/hibiken/asynq
```

You'll also need a running Redis instance.

### **Step 2: Define a task**

In Asynq, a task consists of a task type and a payload.

For example, create a file:

`internal/tasks/email.go`

```
package tasks

import (
    "encoding/json"

    "github.com/hibiken/asynq"
)

const TypeSendWelcomeEmail = "email:welcome"

type WelcomeEmailPayload struct {
    UserID int64 `json:"user_id"`
}

func NewWelcomeEmailTask(userID int64) (*asynq.Task, error) {
    payload, err := json.Marshal(WelcomeEmailPayload{
        UserID: userID,
    })
    if err != nil {
        return nil, err
    }

    return asynq.NewTask(
        TypeSendWelcomeEmail,
        payload,
    ), nil
}
```

Notice that we're defining a task type and a payload structure.

This is conceptually similar to defining a job in BullMQ.

### **Step 3: Enqueue a task from your Gin API**

Let's say you have a user registration endpoint.

After successfully registering the user, you want to send a welcome email five minutes later.

You can enqueue the task like this:

```
task, err := tasks.NewWelcomeEmailTask(user.ID)
if err != nil {
    return err
}

info, err := asynqClient.Enqueue(
    task,
    asynq.ProcessIn(5*time.Minute),
    asynq.MaxRetry(10),
)
if err != nil {
    return err
}

log.Printf("Enqueued task: %s", info.ID)
```

Here:

- `ProcessIn(5*time.Minute)` schedules the task five minutes into the future.
- `MaxRetry(10)` allows up to ten retries if processing fails.
- `Enqueue()` registers the task with Redis.

You can also enqueue a task immediately:

```
_, err := asynqClient.Enqueue(task)
```

Or schedule it for a specific time:

```
_, err := asynqClient.Enqueue(
    task,
    asynq.ProcessAt(time.Now().Add(24*time.Hour)),
)
```

These are similar to BullMQ's delayed jobs.

### **Step 4: Implement a worker**

Now you need something that actually executes the task.

Create:

`internal/workers/email.go`

```
package workers

import (
    "context"
    "encoding/json"
    "log"

    "github.com/hibiken/asynq"

    "your-project/internal/tasks"
)

func HandleWelcomeEmail(
    ctx context.Context,
    task *asynq.Task,
) error {

    var payload tasks.WelcomeEmailPayload

    if err := json.Unmarshal(
        task.Payload(),
        &payload,
    ); err != nil {
        return err
    }

    log.Printf(
        "Sending welcome email to user %d",
        payload.UserID,
    )

    // Implement actual email delivery here.

    return nil
}
```

Notice the function signature:

```
func(context.Context, *asynq.Task) error
```

Returning `nil` means successful processing.

Returning a non-nil error tells Asynq that the task failed and should be retried according to its retry configuration.

### **Step 5: Start the worker server**

Create a separate entry point:

`cmd/worker/main.go`

```
package main

import (
    "log"

    "github.com/hibiken/asynq"

    "your-project/internal/tasks"
    "your-project/internal/workers"
)

func main() {
    redisOpt := asynq.RedisClientOpt{
        Addr: "localhost:6379",
    }

    server := asynq.NewServer(
        redisOpt,
        asynq.Config{
            Concurrency: 10,
        },
    )

    mux := asynq.NewServeMux()

    mux.HandleFunc(
        tasks.TypeSendWelcomeEmail,
        workers.HandleWelcomeEmail,
    )

    if err := server.Run(mux); err != nil {
        log.Fatal(err)
    }
}
```

Run the worker:

```
go run ./cmd/worker
```

Your API application runs separately:

```
go run ./cmd/api
```

Now you have two independent Go processes communicating through Redis.

**This is an important architectural convention:** keep your HTTP server and background worker separate when the application requires independent scaling, deployment and resource management.

## **4. Using River: PostgreSQL-backed background jobs**

Interesting choice for PostgreSQL projects

Another library worth knowing is River.

Unlike Asynq, River uses PostgreSQL (or SQLite) instead of Redis to store and manage jobs.

This is particularly interesting if your application already uses PostgreSQL with `pgx` or `database/sql`.

Its features include:

- Asynchronous job processing.
- Scheduled and periodic jobs.
- Automatic retries.
- Job uniqueness.
- Concurrent workers.
- Transactional job insertion.
- Job monitoring through a web UI.

One particularly interesting feature is **transactional job enqueueing**.

Imagine registering a user and scheduling a welcome email.

With River, you can insert the user and enqueue the email job within the same PostgreSQL transaction.

Conceptually:

```
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}
defer tx.Rollback()

// 1. Insert the user into PostgreSQL.

// 2. Enqueue the welcome email job
// using the same transaction.

// 3. Commit both operations.
return tx.Commit()
```

The advantage is that you avoid a situation where the user is successfully registered but the job fails to be recorded.

If the transaction rolls back, the job insertion rolls back too.

This is one of River's major architectural advantages.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub

Documentation: [River documentation](https://riverqueue.com/?utm_source=chatgpt.com).

## **5. Using robfig/cron: recurring scheduled jobs**

Sometimes you don't need a queue at all.

Imagine you want to:

- Delete expired sessions every night.
- Generate daily reports.
- Synchronize data with an external API every hour.
- Clean up temporary files every Sunday.

For these scenarios, you can use robfig/cron.

Install it:

```
go get github.com/robfig/cron/v3
```

Example:

```
package main

import (
    "log"

    "github.com/robfig/cron/v3"
)

func main() {
    scheduler := cron.New()

    scheduler.AddFunc(
        "0 0 * * *",
        func() {
            log.Println("Running daily background job")
        },
    )

    scheduler.Start()

    select {}
}
```

The expression:

```
0 0 * * *
```

means midnight every day.

Some other examples:

| Cron expression | Schedule                 |
| --------------- | ------------------------ |
| `*/5 * * * *`   | Every 5 minutes          |
| `0 * * * *`     | Every hour               |
| `0 0 * * *`     | Every day at midnight    |
| `0 9 * * 1`     | Every Monday at 9 AM     |
| `0 0 1 * *`     | First day of every month |

Documentation: [robfig/cron on GitHub](https://github.com/robfig/cron?utm_source=chatgpt.com).

One important distinction: cron schedules function execution, but it doesn't inherently provide persistent jobs, distributed task processing or automatic retries like a task queue.

Also, if you run multiple application replicas, each replica will have its own cron scheduler. You must account for that to avoid executing the same scheduled operation multiple times.

## **6. How should you structure a professional Go project?**

For a REST API using Gin, PostgreSQL and background workers, I'd suggest something like this:

```
my-api/
├── cmd/
│   ├── api/
│   │   └── main.go
│   │
│   └── worker/
│       └── main.go
│
├── internal/
│   ├── config/
│   │
│   ├── handler/
│   │
│   ├── service/
│   │
│   ├── repository/
│   │
│   ├── model/
│   │
│   ├── tasks/
│   │   ├── email.go
│   │   └── report.go
│   │
│   ├── workers/
│   │   ├── email.go
│   │   └── report.go
│   │
│   └── scheduler/
│       └── scheduler.go
│
├── migrations/
├── docker-compose.yml
├── .env
└── go.mod
```

The responsibilities:

| Directory             | Responsibility                  |
| --------------------- | ------------------------------- |
| `cmd/api`             | Starts the Gin HTTP server      |
| `cmd/worker`          | Starts background workers       |
| `internal/tasks`      | Defines task types and payloads |
| `internal/workers`    | Implements task execution       |
| `internal/scheduler`  | Registers recurring jobs        |
| `internal/service`    | Contains business logic         |
| `internal/repository` | Handles database operations     |

You don't necessarily need all these directories in a small project. The important thing is separating HTTP handling, job definitions and job execution.

## **7. Which approach should you choose?**

Here's how I'd compare the options:

| Feature             | `time`  | `cron` | Asynq | River      |
| ------------------- | ------- | ------ | ----- | ---------- |
| Periodic jobs       | Yes     | Yes    | Yes   | Yes        |
| Delayed jobs        | Limited | No     | Yes   | Yes        |
| Persistent jobs     | No      | No     | Yes   | Yes        |
| Automatic retries   | No      | No     | Yes   | Yes        |
| Distributed workers | No      | No     | Yes   | Yes        |
| Backend             | Memory  | Memory | Redis | PostgreSQL |

My recommendations:

- **Simple recurring maintenance:** `time.Ticker` or `robfig/cron`.
- **BullMQ-like background processing:** Asynq.
- **Background processing with PostgreSQL:** River.

Given that you're already learning Go REST API development with Gin, `pgx` and PostgreSQL, I'd particularly recommend experimenting with River. It lets you build a fairly sophisticated background processing architecture without introducing Redis as another infrastructure dependency.

One final professional consideration: both Asynq and River should be treated as _at-least-once_ job processing systems. A job may execute more than once, so design important handlers to be idempotent. For example, sending a payment or issuing a refund should not happen twice just because a worker crashed and the job was retried.

**The key takeaway:** Go doesn't have one built-in equivalent to BullMQ. Instead, you choose between lightweight scheduling, cron-based scheduling and a full-fledged distributed job queue depending on your application's requirements.

# Modular programming in Go

Go provides a mechanism for controlling the visibility and accessibility of variables, functions, structs, methods, and other identifiers.

In fact, **Go has a built-in visibility mechanism based on capitalization** rather than access modifiers such as `public`, `private`, and `protected` in languages like Java, C#, or PHP.

This is one of Go's important language design decisions: it keeps visibility rules simple and avoids introducing unnecessary keywords.

## **1. Exported vs. unexported identifiers**

Go uses the first letter of an identifier to determine whether it is accessible outside its package.

| Identifier       | Visibility                   |
| ---------------- | ---------------------------- |
| `Calculate()`    | Exported (public)            |
| `calculate()`    | Unexported (package-private) |
| `User`           | Exported                     |
| `user`           | Unexported                   |
| `MaxConnections` | Exported                     |
| `maxConnections` | Unexported                   |

The rules are:

- An identifier starting with an uppercase letter is **exported** and accessible from other packages.
- An identifier starting with a lowercase letter is **unexported** and accessible only within its own package.

Let's see how this works in practice.

## **2. Practical example**

Imagine you are developing a package named `x` that provides some helper functions.

Your project structure:

```plaintext
myproject/
├── go.mod
├── main.go
└── x/
    └── helpers.go
```

**x/helpers.go**

```go
package x

// Exported function
func Calculate(a, b int) int {
    return add(a, b)
}

// Unexported function
func add(a, b int) int {
    return a + b
}

// Exported variable
var MaxConnections = 100

// Unexported variable
var defaultTimeout = 30
```

Now, in your `main.go`:

```go
package main

import (
    "fmt"
    "myproject/x"
)

func main() {
    result := x.Calculate(10, 20)
    fmt.Println(result) // 30

    fmt.Println(x.MaxConnections) // 100

    // These will cause compilation errors:
    // x.add(10, 20)
    // fmt.Println(x.defaultTimeout)
}
```

As you can see:

- `Calculate` is accessible outside package `x`.
- `add` is accessible only inside package `x`.
- `MaxConnections` is accessible outside package `x`.
- `defaultTimeout` is accessible only inside package `x`.

Notice that `Calculate` can call `add` because both functions belong to the same package.

## **3. Controlling struct fields and methods**

This is particularly interesting because Go also allows you to control the visibility of individual struct fields and methods.

Consider this example:

**x/user.go**

```go
package x

type User struct {
    ID       int
    Username string

    password string
}

// Exported method
func (u *User) SetPassword(password string) {
    u.password = password
}

// Unexported method
func (u *User) validatePassword() bool {
    return len(u.password) >= 8
}
```

Now, from another package:

```go
package main

import (
    "fmt"
    "myproject/x"
)

func main() {
    user := x.User{
        ID:       1,
        Username: "omid",
    }

    user.SetPassword("12345678")

    fmt.Println(user.ID)       // Works
    fmt.Println(user.Username) // Works

    // These are inaccessible:
    // fmt.Println(user.password)
    // user.validatePassword()
}
```

There are a few important things to understand here:

1. The `User` struct itself is exported, so other packages can create instances of it.
2. `ID` and `Username` are exported fields.
3. `password` is an unexported field.
4. `SetPassword()` is an exported method.
5. `validatePassword()` is an unexported method.

Notice that `SetPassword()` can access `password` because it belongs to the same package.

This allows you to expose a struct while keeping some of its internal implementation details hidden.

## **4. An important distinction: Go's encapsulation is package-based**

This is probably the most important conceptual difference compared to languages like Java and C#.

In Java, for example, you can have private methods and fields that are accessible only within their respective classes.

Go doesn't provide that same class-level visibility mechanism.

**In Go, unexported identifiers are accessible throughout their entire package, not just within the struct or file where they are declared.**

For example, suppose you have:

```plaintext
x/
├── user.go
├── auth.go
└── helpers.go
```

All three files belong to package `x`.

Consequently:

- `auth.go` can access the unexported `password` field of `User`.
- `helpers.go` can call the unexported `validatePassword()` method.
- `user.go` can access unexported variables declared in `auth.go`.

The package, rather than the individual struct or source file, is the encapsulation boundary.

This is also why Go encourages developers to organize packages around functionality and responsibilities.

## **5. What about constructors?**

You might wonder how you can initialize structs with private fields from outside their package.

A common Go convention is to provide an exported constructor function.

For example:

```go
package x

type User struct {
    username string
    password string
}

func NewUser(username, password string) *User {
    return &User{
        username: username,
        password: password,
    }
}

func (u *User) Username() string {
    return u.username
}
```

Other packages can create users like this:

```go
user := x.NewUser("omid", "12345678")

fmt.Println(user.Username())
```

They cannot directly modify `username` or `password`, but they can use the functionality exposed by your package.

This is a common way to implement encapsulation and protect internal state in Go.

## **6. Summary: Go visibility rules**

| Element         | Uppercase | Lowercase  |
| --------------- | --------- | ---------- |
| Functions       | Exported  | Unexported |
| Variables       | Exported  | Unexported |
| Constants       | Exported  | Unexported |
| Structs (types) | Exported  | Unexported |
| Struct fields   | Exported  | Unexported |
| Struct methods  | Exported  | Unexported |
| Interfaces      | Exported  | Unexported |

One final detail: Go's rule technically applies to Unicode uppercase letters, not just English A–Z.

For the official definition, see the [Go Language Specification – Exported identifiers](https://go.dev/ref/spec?utm_source=chatgpt.com).

**My recommendation:** As you start building larger Go applications (particularly your Gin + PostgreSQL APIs), pay attention to package boundaries. Keep implementation details unexported by default, and export only the functions, types, methods, and fields that other packages genuinely need. This will help you create clean, maintainable APIs without exposing unnecessary implementation details.
