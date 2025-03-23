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