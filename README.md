# JavaAlgorithms

A personal Java reference for technical interviews and everyday work. Use it to revisit a problem you’ve solved before, compare implementations, or start with a small example when you need to remember how a Java API works.

The project is organized as a collection of examples. Most runnable classes have their own `main` method with sample data and console output. Some classes also expose methods you can call directly. Some files are practice prompts or partial implementations, and several demos have local input paths. Check the notes below before reusing an example.

## Quick start

Install JDK 16 or later and Maven. The effective compiler configuration in [pom.xml](pom.xml) targets Java 16.

From the repository root, build the JAR and run a demo:

```sh
mvn package
java -cp target/classes Algorithms.Array.BinarySearch
# Element found at index 3
```

You can also open `pom.xml` as a Maven project in IntelliJ IDEA, choose a compatible Project SDK, and run the `main` method in a class. Use the package name and case shown in the source when launching from the command line.

To call an algorithm from your own code in this project, import its class and call the public method. For example:

```java
import Algorithms.Leet.TwoSum;
import java.util.Arrays;

class TwoSumExample {
    public static void main(String[] args) {
        int[] indices = new TwoSum().twoSumMap(new int[]{2, 7, 11, 15}, 9);
        System.out.println(Arrays.toString(indices)); // [1, 0]
    }
}
```

For another local Maven project, run `mvn install` here, then add this dependency:

```xml
<dependency>
    <groupId>com.jrathgeber</groupId>
    <artifactId>JavaTricks</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

Package-private methods are available within their Java package. Run the class’s demo to try those examples, or put scratch code in the same package. Some demos use Java assertions as informal checks. In `TwoSum.main`, the first printed expected pair is stale and the assertions compare array references, so use the method example above to check its output.

## Where to start

| To refresh | Start with |
| --- | --- |
| Binary search, in-place sorting, and heaps | [Arrays and strings](#arrays-and-strings) |
| Hash maps, two pointers, and sliding windows | [Interview problems](#interview-problems) |
| Recursive calls and overlapping subproblems | [Recursion and dynamic programming](#recursion-and-dynamic-programming) |
| Graphs, tree traversal, and linked lists | [Graphs, lists, and stacks](#graphs-lists-and-stacks), [Data structures](#data-structures) |
| Java APIs and language features | [Collections and language examples](#collections-and-language-examples), [Streams and threads](#streams-and-threads) |
| Small standalone exercises | [Other examples](#other-examples) |

## Source reference

Each row links to the implementation. Package names such as `Pallindromes` and `Paterns` use the spelling in the source. When a row describes a demo, its entry point is `main` unless another method is named.

### Arrays and strings

| Source | Functions and examples |
| --- | --- |
| [Atoi](src/main/java/Algorithms/Array/Atoi.java) | `myAtoi(String)` attempts signed decimal-prefix parsing into an `int` with overflow clamping. `isNumeric(String)` checks whether a string parses as a number. Review input edge cases before reuse. |
| [BinarySearch](src/main/java/Algorithms/Array/BinarySearch.java) | `binarySearch(arr, l, r, x)` recursively searches a sorted ascending array between inclusive indices and returns the matching index or `-1`. O(log n) time. |
| [DivisiblePair](src/main/java/Algorithms/Array/DivisiblePair.java) | `canPairs(ar, k)` uses remainder counts to check whether all values can be paired so each sum is divisible by `k`. Use a positive divisor and review handling of negative inputs. |
| [Methods](src/main/java/Algorithms/Array/Methods.java) | Demonstrates string-to-character conversion, substrings, sorting, and array copying. |
| [MissingInteger](src/main/java/Algorithms/Array/MissingInteger.java) | `getMissingInt(A)` removes seen values from a set of positive candidates and returns one remaining value. `getMissingNo(a, n)` and `getMissingNumber(a, n)` use the sum formula and XOR for one missing value from 1 through n + 1. |
| [MissingNumber](src/main/java/Algorithms/Array/MissingNumber.java) | `getMissingNo(a, n)` and `getMissingNumber(a, n)` find one missing value from 1 through n + 1 using arithmetic and XOR respectively. The array contains n distinct values from that range. |
| [MissingKth](src/main/java/Algorithms/Array/MissingKth.java) | `findKthLargest1(nums, k)` sorts the array in place in O(n log n) time. `findKthLargest2(nums, k)` uses a size-k min-heap in O(n log k) time for k > 1. Use `1 <= k <= nums.length`. |
| [Quicksort](src/main/java/Algorithms/Array/Quicksort.java) | `sort(arr, low, high)` sorts in place using inclusive bounds. `partition` places the last-element pivot and returns its final index. `printArray` displays the array. Time is O(n log n) on average and O(n²) in the worst case. |
| [RemoveDupes](src/main/java/Algorithms/Array/RemoveDupes.java) | `removeDuplicates(arr, n)` compacts distinct values from the sorted first n elements into the front of the same array and returns the valid prefix length. |
| [Reverse](src/main/java/Algorithms/Array/Reverse.java) | `reverse`, `reverseLeetSolution`, and `reverseFromComments` compare approaches to reversing the decimal digits of a signed integer. The arithmetic variants return zero on overflow. |
| [Shuffle](src/main/java/Algorithms/Array/Shuffle.java) | `shuffleArray(ar)` shuffles in place with Fisher–Yates. `shuffleWithList(arr)` overwrites part of the array with shuffled indices. Use `shuffleArray` to shuffle the original values. |
| [LongString](src/main/java/Algorithms/Misc/LongString.java) | `lengthOfLongestSubstringTwoDistinct(s)` returns the length of the longest contiguous window with at most two distinct characters. |
| [Roman](src/main/java/Algorithms/Misc/Roman.java) | `intToRoman(num)` renders an integer as a Roman numeral. The demo reads standard input. |
| [ZigZag](src/main/java/Algorithms/Misc/ZigZag.java) | `convert(s, numRows)` attempts to lay text out in a zigzag and read it by row. Start with the sample in the demo. |

### Interview problems

| Source | Functions and examples |
| --- | --- |
| [TwoSum](src/main/java/Algorithms/Leet/TwoSum.java) | `twoSumBrute(nums, target)` checks all pairs in O(n²) time. `twoSumMap(nums, target)` looks up complements in expected O(n) time and O(n) space. Both return zero-based indices and use `[0, 0]` when no pair exists. |
| [ThreeSum](src/main/java/Algorithms/Leet/ThreeSum.java) | `threeSum(nums)` and `threeSum_nick(nums)` sort the input in place, then scan for zero-sum triplets using two pointers. The scan takes O(n²) time. |
| [LongestSubstring](src/main/java/Algorithms/Leet/LongestSubstring.java) | `lengthOfLongestSubstringBF`, `lengthOfLongestSubstringMW`, and `lengthOfLongestSubstringIO` compare brute force and sliding-window approaches to the longest substring without repeating characters. |
| [OneBits](src/main/java/Algorithms/Bits/OneBits.java) | `hammingWeight(n)` counts set bits in the 32-bit representation of an integer. |
| [OneTwoBits](src/main/java/Algorithms/Bits/OneTwoBits.java) | `isOneBitCharacter(bits)` checks whether a final zero is a standalone character in an encoding where `0` is one bit and `10` or `11` is two bits. |
| [BinaryGap](src/main/java/Algorithms/Codility/BinaryGap.java) | `getGap`, `getGapDave`, and `random_dude` compare ways to find the longest run of zeros bounded by ones in the binary representation of a positive integer. |
| [CountDiv](src/main/java/Algorithms/Codility/CountDiv.java) | `solution_jason(a, b, k)` enumerates the inclusive range. `solution_dave(a, b, k)` uses arithmetic to count multiples of positive `k`. |
| [CyclicRotation](src/main/java/Algorithms/Codility/CyclicRotation.java) | `solution_j_left` rotates left. `solution_j`, `solution_d`, and `solution_yt` rotate right. The methods operate on the supplied array. `reverse(nums, start, end)` reverses an inclusive range in place. |
| [Distinct](src/main/java/Algorithms/Codility/Distinct.java) | `solution(A)` counts distinct values with a set. |
| [FrogJmp](src/main/java/Algorithms/Codility/FrogJmp.java) | `solution_dave` calculates the jump count needed to reach or pass the target. `solution` uses integer division before rounding and can undercount. |
| [FrogRiverOne](src/main/java/Algorithms/Codility/FrogRiverOne.java) | `solution_j` and `solution_d` explore finding the earliest index at which leaf positions cover the crossing from 1 through x. |
| [GraphCyclicality](src/main/java/Algorithms/Codility/GraphCyclicality.java) | `solution(A, B)` is an unfinished graph-cycle exercise that currently returns `true`. |
| [MissingInteger](src/main/java/Algorithms/Codility/MissingInteger.java) | `getMissingInt`, `getMissingNo`, and `getMissingNumber` repeat the positive-candidate scan, sum, and XOR approaches from the array examples. |
| [OddOccurrencesInArray](src/main/java/Algorithms/Codility/OddOccurrencesInArray.java) | `solution_j` and `solution_d` explore finding the unpaired value in an array of otherwise paired values. |
| [PassingCars](src/main/java/Algorithms/Codility/PassingCars.java) | `solution_1` counts pairs by scanning ahead. `solution_2` accumulates the number of eastbound cars seen and adds it at each westbound car. |
| [PermCheck](src/main/java/Algorithms/Codility/PermCheck.java) | `solution_jason` sorts in place and checks consecutive values. `solution_dave` checks for the expected members of 1 through n. |
| [PermMissingElem](src/main/java/Algorithms/Codility/PermMissingElem.java) | `solution(A)` scans for a missing permutation member. Review the upper endpoint and empty-input cases before reuse. |
| [TapeEquilibrium](src/main/java/Algorithms/Codility/TapeEquilibrium.java) | `solution_perplexity` and `solution_d` compare ways to minimize the absolute difference between sums on the two sides of a nonempty split. |
| [zTemplate](src/main/java/Algorithms/Codility/zTemplate.java) | Practice scaffold with placeholder overloads of `solution` for an integer and an integer array. |

### Palindromes

| Source | Functions and examples |
| --- | --- |
| [Closest](src/main/java/Algorithms/Pallindromes/Closest.java) | `nearestPalindromic(n)` is a stub for the nearest numerical palindrome. It returns `"121"` for every input. |
| [Count](src/main/java/Algorithms/Pallindromes/Count.java) | `countPalindromicSubsequences(S)` is a stub for counting distinct nonempty palindromic subsequences. It returns `6`. |
| [Largest](src/main/java/Algorithms/Pallindromes/Largest.java) | Practice prompt for the largest palindrome product of two n-digit numbers. |
| [LinkedList](src/main/java/Algorithms/Pallindromes/LinkedList.java) | Linked-list palindrome exercise scaffold. |
| [Longest](src/main/java/Algorithms/Pallindromes/Longest.java) | `longestPalindrome(s)` is a stub for finding the longest palindrome that can be assembled from the input characters. It returns `6`. |
| [LongestSubsequence](src/main/java/Algorithms/Pallindromes/LongestSubsequence.java) | Practice prompt for longest palindromic subsequence length. |
| [LongestSubstring](src/main/java/Algorithms/Pallindromes/LongestSubstring.java) | Exercise scaffold. The source comment describes the nearest numerical palindrome. |
| [Pairs](src/main/java/Algorithms/Pallindromes/Pairs.java) | `palindromePairs(words)` is a stub for finding ordered word-index pairs and returns an empty list. |
| [Partition](src/main/java/Algorithms/Pallindromes/Partition.java) | Practice prompt for listing all partitions into palindromic substrings. |
| [Partition2](src/main/java/Algorithms/Pallindromes/Partition2.java) | Practice prompt for the minimum cuts needed for a palindrome partition. |
| [Permutation](src/main/java/Algorithms/Pallindromes/Permutation.java) | Placeholder for a palindrome permutation exercise. |
| [Permutation2](src/main/java/Algorithms/Pallindromes/Permutation2.java) | Placeholder for a second palindrome permutation exercise. |
| [Prime](src/main/java/Algorithms/Pallindromes/Prime.java) | Practice prompt for finding the smallest prime palindrome at or above an input. |
| [Shortest](src/main/java/Algorithms/Pallindromes/Shortest.java) | Practice prompt for forming the shortest palindrome by prepending characters. |
| [Substrings](src/main/java/Algorithms/Pallindromes/Substrings.java) | Practice prompt for counting palindromic substrings by position. |
| [Super](src/main/java/Algorithms/Pallindromes/Super.java) | Practice prompt for counting palindromes in a range whose square roots are also palindromes. |
| [Valid](src/main/java/Algorithms/Pallindromes/Valid.java) | `isPalindrome(s)` checks after dropping nonalphanumeric characters and ignoring case. `isPalindromeString` compares mirrored characters. |
| [Valid2](src/main/java/Algorithms/Pallindromes/Valid2.java) | `validPalindrome(s)` tests whether a string can be a palindrome after at most one deletion. `isPalindromeString` checks mirrored characters in a candidate. |

### Recursion and dynamic programming

| Source | Functions and examples |
| --- | --- |
| [Fib](src/main/java/Algorithms/Dynamic/Fib.java) | `fib(n)` uses direct recursion. `fibDynamic(n)` fills a table in linear time. Both return `int` values that can overflow. |
| [Ugly](src/main/java/Algorithms/Dynamic/Ugly.java) | Placeholder for an ugly-number exercise. |
| [Factorial](src/main/java/Algorithms/Recursion/Factorial.java) | `factorial(n)` recursively computes n! for nonnegative inputs. Use n ≤ 20 for a result that fits in a `long`. `printFun` illustrates output before and after a recursive call. |
| [Fibonacci](src/main/java/Algorithms/Recursion/Fibonacci.java) | `fibonacci(n)` computes a Fibonacci number by direct recursion. The demo shows the cost of repeated subproblems. |
| [Fibonacci_memoization](src/main/java/Algorithms/Recursion/Fibonacci_memoization.java) | `fibonacci(n)` caches previously computed Fibonacci values in the demo’s memoization table. |
| [PowX](src/main/java/Algorithms/Recursion/PowX.java) | `myPowX`, `pX`, `pow`, and `myPow` compare implementations of exponentiation. `pow` works with integer values. Compare zero and negative exponent handling across the variants. |
| [RecursionTutorial](src/main/java/Algorithms/Recursion/RecursionTutorial.java) | `sayHi(count)` demonstrates a recursive countdown and base case. |

### Graphs, lists, and stacks

| Source | Functions and examples |
| --- | --- |
| [DemoGraph](src/main/java/Algorithms/Graph/DemoGraph.java) | Constructs a sample weighted graph and exercises its operations. |
| [Graph](src/main/java/Algorithms/Graph/Graph.java) | Construct an empty graph or initialize it from vertices. `addVertex`, `containsVertex`, `getVertex`, `removeVertex`, and `vertexKeys` manage labels. `addEdge` (default or explicit weight), `containsEdge`, `removeEdge`, and `getEdges` manage undirected edges. |
| [Edge](src/main/java/Algorithms/Graph/Edge.java) | Construct an edge from two vertices with optional weight. `getOne`, `getTwo`, and `getNeighbor` look up endpoints. `getWeight` and `setWeight` access the weight. `compareTo` orders by weight. `equals`, `hashCode`, and `toString` define identity and display. |
| [Vertex](src/main/java/Algorithms/Graph/Vertex.java) | Construct a labeled vertex. `addNeighbor`, `containsNeighbor`, `getNeighbor`, both `removeNeighbor` overloads, `getNeighborCount`, and `getNeighbors` manage incident edges. `getLabel`, `equals`, `hashCode`, and `toString` expose label-based identity and display. |
| [DeleteNthLastNode](src/main/java/Algorithms/List/DeleteNthLastNode.java) | `push` adds a node to the list head. `removeNthFromEnd` and `removeNthFromEndTwoPointer` demonstrate deletion given a head and a one-based distance from the end. The node type is internal to the example. |
| [PrintNthLastNode](src/main/java/Algorithms/List/PrintNthLastNode.java) | `push` adds a node at the head. `printNthFromLast(n)` measures the list then prints the value at a one-based position from the end. |
| [BracketChecker](src/main/java/Algorithms/Stack/BracketChecker.java) | Construct with a string and call `check()` to print delimiter mismatch diagnostics. Its internal stack has `push`, `pop`, `peek`, and `isEmpty`. The demo reads standard input. |
| [BinaryTreeTilt](src/main/java/Algorithms/Trees/BinaryTreeTilt.java) | Practice scaffold for binary tree tilt, the sum of absolute differences between left and right subtree sums at each node. |

### Data structures

| Source | Functions and examples |
| --- | --- |
| [MyArrayList](src/main/java/Structures/MyArrayList.java) | Construct an empty resizable array. `add` appends, `get` reads by zero-based index, and `ensureCapacity` grows the backing array internally. |
| [MyGraph](src/main/java/Structures/MyGraph.java) | `addVertex`, `removeVertex`, `addEdge`, `removeEdge`, and `getAdjVertices` maintain a labeled adjacency list. `breadthFirstTraversal(graph, root)` returns labels in visitation order. |
| [MyList](src/main/java/Structures/MyList.java) | `addToHead` and `addToTail` append at either end. `insertAfter`, `update`, and `delete` locate nodes by string value. `print` displays the list. |
| [MyListDoubly](src/main/java/Structures/MyListDoubly.java) | `addAt` and `removeAt` edit a circular doubly linked list by position. `getCount` returns its size and `traverseClockwise` and `traverseAnticlockwise` print both directions. `DoublyNode` exposes `getPrev/setPrev`, `getNext/setNext`, `getInfo/setInfo`, and `compareTo`. |
| [MyMap](src/main/java/Structures/MyMap.java) | Construct with a default or explicit bucket capacity. `put` inserts or updates a key, `get` looks it up, `getHash` returns the key’s raw hash code, and `getBucketSize` currently returns the constant `4`. The chained `Entry` exposes `getKey`, `getValue/setValue`, and `getNext/setNext`. |
| [MyQueue](src/main/java/Structures/MyQueue.java) | `add` enqueues, `remove` dequeues, `peek` reads the front, and `isEmpty` tests for entries. `remove` and `peek` throw on an empty queue. |
| [MyStack](src/main/java/Structures/MyStack.java) | `push` adds a value on top, `pop` removes it, `peek` reads it, and `isEmpty` checks for entries. `pop` and `peek` throw on an empty stack. |
| [MyTree](src/main/java/Structures/MyTree.java) | `add` inserts into an unbalanced binary search tree. `addRecursive`, `containsNodeRecursive`, and `deleteRecursive` implement internal insertion, lookup, and deletion. `traverseInOrder`, `traversePreOrder`, `traversePostOrder`, and `traverseLevelOrder` print traversal orders. |
| [MyTrie](src/main/java/Structures/MyTrie.java) | `insert` adds a word, `containsNode` checks whole-word membership, `delete` removes a word and prunes unneeded branches, and `isEmpty` tests whether the root reference is null, so it can report false for a trie with no words. Internal nodes expose `getChildren`, `isEndOfWord`, and `setEndOfWord`. |
| [MyVector](src/main/java/Structures/MyVector.java) | Construct a zero vector by dimension or pass coordinates. `length` returns the dimension and `cartesian` reads a coordinate. `dot`, `magnitude`, `distanceTo`, `plus`, `minus`, `times`, `scale`, and `direction` implement vector math. `toString` formats the coordinates. Use equal dimensions for binary operations and a nonzero vector for `direction`. |

### Collections and language examples

| Source | Functions and examples |
| --- | --- |
| [Months](src/main/java/Collections/Array/Months.java) | Demonstrates array initialization and iteration with month names. |
| [JavaLinkedList](src/main/java/Collections/LinkedList/JavaLinkedList.java) | Demonstrates insertion, removal, and traversal with Java’s linked list. |
| [LinkedListExample](src/main/java/Collections/LinkedList/LinkedListExample.java) | A second Java linked-list walkthrough. |
| [Reverse](src/main/java/Collections/List/Reverse.java) | Demonstrates reversing a Java list. |
| [HashMapEg](src/main/java/Collections/Map/HashMapEg.java) | Demonstrates storing and looking up key-value pairs in a hash map. |
| [ArrayBlocking](src/main/java/Collections/Queues/ArrayBlocking.java) | `makeThem()` creates the queues and `loadThem()` demonstrates adding elements to bounded queues. |
| [BBQ](src/main/java/Collections/Queues/BBQ.java) | Demonstrates Java’s blocking queue API. |
| [PriorityQueue](src/main/java/Collections/Queues/PriorityQueue.java) | `testIt()` demonstrates queue ordering, including a custom string comparator’s `compare` method. |
| [SetAndHashSet](src/main/java/Collections/Set/SetAndHashSet.java) | Demonstrates uniqueness with a hash set. |
| [StacksRFun](src/main/java/Collections/Stack/StacksRFun.java) | Demonstrates Java’s `Stack` operations. |
| [VectorTesting](src/main/java/Collections/Vector/VectorTesting.java) | Demonstrates Java’s `Vector` collection. |
| [CloneableExample](src/main/java/Copying/CloneableExample.java) | `setStr` changes the sample value, `display` prints it, and `clone` demonstrates object copying through `Cloneable`. |
| [Galaxy](src/main/java/Copying/Galaxy.java) | Construct from a mass and name or copy an existing object. `newInstance` is a copy factory. `getMass`, `setMass`, and `getName` expose the example state. |
| [Galaxy](src/main/java/Algorithms/Copying/Galaxy.java) | A second location for the `Galaxy` copy-constructor and `newInstance` example with the same accessors. |
| [Creating](src/main/java/Annotations/Creating.java) | Demonstrates finding custom annotations at runtime and using reflection to invoke methods or inspect fields. |
| [Cat](src/main/java/Annotations/Cat.java) | Construct with a name. `getName/setName`, `getAge/setAge`, and `toString` expose its state. `meow` and `eat` are sample methods for the reflection demo. |
| [ImportantString](src/main/java/Annotations/ImportantString.java) | Field annotation used by the reflection demo. |
| [RunNow](src/main/java/Annotations/RunNow.java) | Method annotation used by the reflection demo. |
| [VeryImportnant](src/main/java/Annotations/VeryImportnant.java) | Type annotation used by the reflection demo. |
| [ComparatorTest](src/main/java/Lambdas/ComparatorTest.java) | Compares different implementations of `compare(Person, Person)`, including lambda-based sorting. |
| [Gender](src/main/java/Lambdas/Gender.java) | Enum used by the person examples. |
| [Person](src/main/java/Lambdas/Person.java) | `Builder` provides `givenName`, `surName`, `age`, `gender`, `email`, `phoneNumber`, `address`, and `build`. A `Person` exposes `getGivenName`, `getSurName`, `getAge`, `print`, `printName`, and `toString`. `createShortList` supplies sample data. |
| [RunnableTest](src/main/java/Lambdas/RunnableTest.java) | Demonstrates implementing `Runnable.run()` with an anonymous class and a lambda. |
| [Builder](src/main/java/Paterns/Builder.java) | `CivilEngineer.constructHouse` invokes `buildBasement`, `buildStructure`, `bulidRoof`, and `buildInterior` on an igloo or tipi builder. `getHouse` retrieves the result. The house provides `setBasement`, `setStructure`, `setRoof`, and `setInterior`. |
| [Decorator](src/main/java/Paterns/Decorator.java) | `SimpleTroll` and `ClubbedTroll` expose `attack`, `getAttackPower`, and `fleeBattle`. The decorator wraps a troll to add behavior. `saveMiddleEarth` runs the example. |
| [Singleton](src/main/java/Paterns/Singleton.java) | `getSingleton()` retrieves the shared instance and `printSingleton()` prints it. |
| [FactoryPatternDemo](src/main/java/Paterns/Factory/FactoryPatternDemo.java) | Requests different shapes from the factory and calls `draw()`. |
| [ShapeFactory](src/main/java/Paterns/Factory/ShapeFactory.java) | `getShape(shapeType)` maps a shape name to a concrete shape. |
| [Shape](src/main/java/Paterns/Factory/Shape.java) | Interface declaring `draw()`. |
| [Circle](src/main/java/Paterns/Factory/Circle.java) | `draw()` prints the circle implementation’s message. |
| [Rectangle](src/main/java/Paterns/Factory/Rectangle.java) | `draw()` prints the rectangle implementation’s message. |
| [Square](src/main/java/Paterns/Factory/Square.java) | `draw()` prints the square implementation’s message. |

### Streams and threads

| Source | Functions and examples |
| --- | --- |
| [Example](src/main/java/Streams/Example.java) | `streamOf(list)` creates a stream from a list or an empty stream for a null list. `testIt` and `wasCalled` support pipeline examples. The sample `Product` has `getPrice` and `getName` helpers. |
| [FileStreams](src/main/java/Streams/FileStreams.java) | Reads text with `Files.lines`. Set the hard-coded `F:/GitHub/JavaAlgorithms/pom.xml` path to a file on your machine before running. |
| [FilterExample](src/main/java/Streams/FilterExample.java) | Shows filtering with a predicate (`test`, `isJason`) and consuming results (`accept`). |
| [FlatMapExample](src/main/java/Streams/FlatMapExample.java) | Flattens users’ phone-number lists with `flatMap`. `isJason` is a predicate helper. The nested `User` exposes `getName/setName`, `getAge/setAge`, `getPhoneNumbers/setPhoneNumbers`, and `toString`. |
| [MapperExample](src/main/java/Streams/MapperExample.java) | Shows `map` from names to users, including `apply` and the `isJason` predicate. The nested `User` exposes `getName/setName`, `getAge/setAge`, and `toString`. |
| [MapperIntExample](src/main/java/Streams/MapperIntExample.java) | Shows mapping to users and extracting a primitive `IntStream`. The example includes `apply`, `isJason`, and a nested `User` with `getName/setName`, `getAge/setAge`, and `toString`. |
| [OptionalTutorial](src/main/java/Streams/OptionalTutorial.java) | `findCatByName` returns an `Optional<Cat>` for the demo. The nested cat exposes `getName/setName`, `getAge/setAge`, and `toString`. |
| [PeekExample](src/main/java/Streams/PeekExample.java) | Uses `peek` to observe a pipeline and `isJason` to filter names. |
| [Deadlock](src/main/java/Threads/Deadlock.java) | `getRunnableA` and `getRunnableB` create tasks whose `run()` methods acquire locks in opposite order. The demo can hang by design. |
| [Extend_Thread](src/main/java/Threads/Extend_Thread.java) | Starts a subclass of `Thread` whose `run()` contains the worker code. |
| [Implement_Runnable](src/main/java/Threads/Implement_Runnable.java) | Starts a thread with a task whose `run()` comes from `Runnable`. |
| [Multithreading](src/main/java/Threads/Multithreading.java) | Creates and starts several numbered workers. |
| [MultithreadingThing](src/main/java/Threads/MultithreadingThing.java) | Construct with a worker number. `run()` executes as a `Runnable`. |
| [MultithreadingThingExt](src/main/java/Threads/MultithreadingThingExt.java) | Construct with a worker number. `run()` executes as a `Thread` subclass. |
| [Stats](src/main/java/Threads/Stats.java) | Demonstrates worker threads and their `run()` behavior. |
| [VolatileTest](src/main/java/Threads/VolatileTest.java) | The listener and writer `run()` methods demonstrate visibility of updates to a shared volatile value. |

### Other examples

| Source | Functions and examples |
| --- | --- |
| [AvgTest](src/main/java/Algorithms/Misc/AvgTest.java) | Compares integer division with floating-point division when averaging. |
| [Square](src/main/java/Algorithms/Misc/Square.java) | Reads coordinate input from standard input and works through a square-detection exercise. |
| [Test](src/main/java/Algorithms/Misc/Test.java) | Reads lines from standard input, echoes them, and prints each parsed integer squared. |
| [Vt](src/main/java/Algorithms/Misc/Vt.java) | Scratch demo with a local person model and an `isPalindrome` helper. |
| [TestGarbage1](src/main/java/GC/TestGarbage1.java) | Legacy garbage collection example. `finalize()` prints when invoked. The timing of finalization is unpredictable. |
| [ArrayCopyTest](src/main/java/Testing/ArrayCopyTest.java) | Standalone timing comparison of array-copy approaches. |
| [BondCalcTest](src/main/java/Finance/BondCalcTest.java) | Runs sample bond price and yield calculations. |
| [BondCalculator](src/main/java/Finance/BondCalculator.java) | Construct with a bond type, day-count basis, and bond terms. `calcBondPrice` and `calcBondYield` dispatch by type. `calcCouponBondPrice`, `calcDiscountBondPrice`, `calcDiscountBondYield`, and `calcCouponBondYield` perform the individual calculations. `calcPriceFunction` computes the internal coupon price and derivative. `decreaseDays`, `decreaseDays30`, `isLeapYear`, `calcDays360By30`, `getDaysToDate`, `getDaysInYear`, and `decodeDates` support date handling. `BasisType.getValue/getType` map basis codes. `CalcResult` exposes `getValue/setValue`, `getDerivative/setDerivative`, `getAccuracy/setAccuracy`, and `getIterations/setIterations`. |
| [Duration](src/main/java/Finance/Duration.java) | Reference notes on bond duration. |
| [Futures](src/main/java/Finance/Futures.java) | Reference notes on futures. |
| [Mortgage](src/main/java/Finance/Mortgage.java) | Runs a mortgage calculation example. |
| [Repo](src/main/java/Finance/Repo.java) | Works through repurchase-agreement examples with `haircut`, `mmargin`, and `gap` helpers. |
| [day1](src/main/java/Advent/day1/day1.java) | Sonar depth-measurement exercise. Reads a hard-coded input on the M: drive. |
| [day2](src/main/java/Advent/day2/day2.java) | Submarine navigation exercise. Reads a hard-coded input on the M: drive. |
| [day3](src/main/java/Advent/day3/day3.java) | Binary diagnostic exercise. `getGamma(data)` computes a gamma-rate bit string. The demo reads `input/M_advent3.txt` using a Windows-style path. |
| [D4_Main](src/main/java/Advent/day4/D4_Main.java) | Bingo exercise. Reads `input/J_advent4.txt` using a Windows-style path. |
| [D4_Board](src/main/java/Advent/day4/D4_Board.java) | Construct from board rows. `call(num)` marks a number, `checkForWin()` checks for bingo, and `score(num)` computes the score. |
| [D4_Tile](src/main/java/Advent/day4/D4_Tile.java) | Construct from row, column, and value. `getRow`, `getCol`, `getValue`, and `getCalled` read tile state. `call()` marks the tile. |
| [D5_Main](src/main/java/Advent/day5/D5_Main.java) | Hydrothermal vent overlap exercise. Reads `input/M_advent5.txt` using a Windows-style path. |
| [Line](src/main/java/Advent/day5/Line.java) | Construct from two endpoints. `getX1`, `getY1`, `getX2`, `getY2`, and `toString` expose coordinates and display. |
| [Point](src/main/java/Advent/day5/Point.java) | Construct from coordinates. `getCrossings` reads the count, `addCrossing` increments it, and `compare` compares coordinates. |
| [D6_Main](src/main/java/Advent/day6/D6_Main.java) | Empty Day 6 exercise scaffold. |
| [D7_Main](src/main/java/Advent/day7/D7_Main.java) | Empty Day 7 exercise scaffold. |
| [D8_Main](src/main/java/Advent/day8/D8_Main.java) | Seven-segment display exercise. Reads a hard-coded input on the M: drive. |
