# Go Hello World

A minimal Go project that prints `Hello, World!` to the terminal.  
Use this as a starting point for learning Go or testing your Go toolchain.

## Prerequisites

- [Go](https://go.dev/dl/) installed (version 1.20+ recommended)
- A terminal / command prompt

Verify your installation:

```bash
go version # go version go1.24.1 darwin/arm64
```

## Project Structure

```text
.
├── main.go
└── README.md
```

## main.go

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

## Run the Program

From the project root (where `main.go` is located):

```bash
go run main.go
```

You should see:

```text
Hello, World!
```

## Build a Binary

To compile the program into an executable:

```bash
go build -o hello
```

Run the compiled binary:

- On Linux/macOS:

  ```bash
  ./hello
  ```

- On Windows:

  ```bash
  hello.exe
  ```

Again, you should see:

```text
Hello, World!
```