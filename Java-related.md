# try-with-resources
The **try-with-resources** statement in Java is used to ensure that resources (such as files, streams, or sockets) are automatically closed after they are no longer needed. This is particularly useful for managing resources that implement the `AutoCloseable` interface, such as `BufferedReader`, `FileReader`, and others.

### Why Use Try-With-Resources?

1. **Automatic Resource Management**: When you use a try-with-resources block, Java automatically closes the resource (e.g., `BufferedReader`) at the end of the block, even if an exception occurs. This eliminates the need to explicitly call the `close()` method.

2. **Avoid Resource Leaks**: If you forget to close a resource manually, it can lead to resource leaks (e.g., open file handles or memory usage). Try-with-resources ensures that resources are properly closed, preventing such leaks.

3. **Cleaner Code**: It simplifies the code by removing the need for a `finally` block to close resources.

