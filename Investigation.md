# Tips given by ChatGPT:

## Short explanation of key topics:
To successfully complete your project, you'll need to focus on several key areas:

### 1. **Understanding Binary Search Trees (BST):**
   - **Concept and Properties:** A BST is a type of binary tree where each node has at most two children. The left subtree of a node contains only nodes with keys less than the node's key, and the right subtree contains only nodes with keys greater than the node's key. This property facilitates efficient search, insertion, and deletion operations. 

### 2. **Implementing a Generic BST in Java:**
   - **Node Structure:** Each node should contain the data and references to its left and right child nodes.
   - **Core Operations:** Implement methods for insertion, search, and traversal (in-order, pre-order, post-order). These operations are fundamental for manipulating and accessing data within the BST. 

### 3. **Utilizing TreeMap for Tree-Based Map Functionality:**
   - **TreeMap Overview:** Java's `TreeMap` class implements the `NavigableMap` interface and is based on a Red-Black tree, a self-balancing BST. It maintains key-value pairs in ascending order of the keys, ensuring that operations like `get`, `put`, and `remove` have a time complexity of O(log n). 
   - **Application in Your Project:** Using `TreeMap` can simplify the implementation of a map based on trees, as it inherently manages the sorting and balancing of the tree structure.

### 4. **Reading and Parsing CSV Files in Java:**
   - **CSV Handling:** Learn to read CSV files using classes like `BufferedReader` or libraries such as OpenCSV. This will enable you to load product data into your BST or `TreeMap`.
   - **Data Mapping:** Map the relevant CSV fields (SKU, Price_Retail, Price_Current, Product_Name, Category) to your data structure to facilitate efficient data retrieval.

### 5. **Implementing Search Functionality by SKU:**
   - **Key-Based Retrieval:** Utilize the BST's or `TreeMap`'s search capabilities to locate products by their SKU, allowing you to retrieve and display the associated product information.

### 6. **Developing Unit Tests with JUnit:**
   - **Testing Insert and Search Methods:** Write unit tests to verify the correctness of your BST's or `TreeMap`'s insertion and search functionalities. This ensures reliability and helps identify potential issues early in the development process.

### 7. **Handling Large Datasets Efficiently:**
   - **Performance Considerations:** Given the dataset's size (over 40,000 SKUs), ensure that your data structures and algorithms are optimized for performance. Efficient memory management and algorithmic efficiency are crucial.

## Guide to implement test-driven-design:

<html><body>
<!--StartFragment--><html><head></head><body><p>Using a <strong>Test-Driven Development (TDD) approach</strong> for your BST-based project requires a structured workflow where tests guide your implementation. Follow these steps:</p>
<hr>
<h3><strong>1. Define Requirements and Plan Test Cases</strong></h3>
<h3><strong>Understand the Functional Requirements</strong></h3>
<ul>
<li>Read a CSV file and load products into a BST.</li>
<li>Search for a product by SKU.</li>
<li>Return the lowest <strong>Price_Current</strong> along with other product details.</li>
<li>Write unit tests for <strong>insert</strong> and <strong>search</strong> operations.</li>
</ul>
<h4><strong>Write Test Cases First</strong></h4>
<p>Before implementing any functionality, define JUnit test cases:</p>
<ul>
<li><strong>BST Operations:</strong>
<ul>
<li>Insert a node into the BST.</li>
<li>Search for an existing node by SKU.</li>
<li>Search for a non-existing SKU (should return null or an appropriate error).</li>
</ul>
</li>
<li><strong>CSV Handling:</strong>
<ul>
<li>Read a sample CSV file and verify data is correctly parsed.</li>
<li>Insert parsed data into the BST and ensure correct storage.</li>
</ul>
</li>
<li><strong>Product Lookup:</strong>
<ul>
<li>Given an SKU, the BST returns the expected <strong>Price_Current</strong> and product details.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>2. Implement Tests and Follow the TDD Cycle</strong></h3>
<p>Use the <strong>Red-Green-Refactor</strong> approach:</p>
<ol>
<li>
<p><strong>Write a failing test (Red Stage)</strong></p>
<ul>
<li>Example: Write a test that inserts a node and expects it to be found.</li>
<li>The test will fail initially because there’s no implementation yet.</li>
</ul>
</li>
<li>
<p><strong>Write minimal code to pass the test (Green Stage)</strong></p>
<ul>
<li>Implement only the necessary code to make the test pass.</li>
</ul>
</li>
<li>
<p><strong>Refactor the code while keeping tests passing (Refactor Stage)</strong></p>
<ul>
<li>Optimize data structures or improve efficiency without changing functionality.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>3. Breakdown of Tasks</strong></h3>

Stage | Task
-- | --
Step 1: Project Setup | Set up a Java project with JUnit and import necessary libraries (e.g., OpenCSV).
Step 2: Define Tests (RED) | Write JUnit tests for BST insertion and search.
Step 3: Implement BST (GREEN) | Implement insert() and search() methods minimally to pass tests.
Step 4: Refactor BST | Optimize BST implementation (e.g., balancing improvements if needed).
Step 5: CSV Handling Tests (RED) | Write tests to validate correct CSV reading.
Step 6: Implement CSV Parsing (GREEN) | Use OpenCSV or BufferedReader to read and parse CSV.
Step 7: Insert Parsed Data into BST | Ensure the BST correctly stores parsed product information.
Step 8: Implement Search Functionality | Given an SKU, return Price_Current, Price_Retail, Product_Name, Category.
Step 9: Final Refactor & Performance Check | Test with large datasets, optimize memory usage.
Step 10: Git Versioning | Commit after every significant change. Ensure at least 3 commits.


<hr>
<h3><strong>4. Code Example: TDD for BST Insert</strong></h3>
<h4><strong>Step 1: Write the test (RED)</strong></h4>
<pre><code class="language-java">import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;

public class BSTTest {
    @Test
    public void testInsertAndSearch() {
        BinarySearchTree&lt;Product&gt; bst = new BinarySearchTree&lt;&gt;();
        Product p1 = new Product("12345", 200, 150, "Microwave", "Kitchen");

        bst.insert(p1);

        Product result = bst.search("12345");
        assertNotNull(result);
        assertEquals("Microwave", result.getProductName());
        assertEquals(150, result.getPriceCurrent());
    }
}
</code></pre>
<p>This test will <strong>fail</strong> initially since <code>BinarySearchTree</code> and <code>insert()</code> are not implemented.</p>
<h4><strong>Step 2: Implement Minimal Code (GREEN)</strong></h4>
<pre><code class="language-java">class BinarySearchTree&lt;T extends Comparable&lt;T&gt;&gt; {
    private class Node {
        T data;
        Node left, right;
        Node(T data) { this.data = data; }
    }

    private Node root;

    public void insert(T data) {
        root = insertRec(root, data);
    }

    private Node insertRec(Node root, T data) {
        if (root == null) return new Node(data);
        if (data.compareTo(root.data) &lt; 0) root.left = insertRec(root.left, data);
        else root.right = insertRec(root.right, data);
        return root;
    }

    public T search(T key) {
        return searchRec(root, key);
    }

    private T searchRec(Node root, T key) {
        if (root == null || root.data.equals(key)) return root != null ? root.data : null;
        return key.compareTo(root.data) &lt; 0 ? searchRec(root.left, key) : searchRec(root.right, key);
    }
}
</code></pre>
<p>Now the test should pass.</p>
<h4><strong>Step 3: Refactor (if necessary)</strong></h4>
<ul>
<li>Improve efficiency.</li>
<li>Use <strong>iterative insertion</strong> instead of recursion if needed.</li>
</ul>
<hr></body></html><!--EndFragment-->
</body>
</html>
