Longest common subsequence (LCS) between 2 arrays a, b, and index i, j is defined as 
<p>
<code>
LCS(i,j) => the longest common subsequence between a and b up to and including elements at the ith and jth position.
</code>
</p>


<p>
<code>
LCS(i,j) = LCS(i-1, j-1) + 1; if a[i] == b[j]
</code>
</p>

<p>
<code>
         = max(LCS(i-1, j), LCS(i, j-1)) otherwise
</code>
</p>
<p>
<code>
         = 0 if i == -1 or j == -1
</code>
</p>

```java
@Getters
@RequiredArgsConstructor
@EqualsAndHashCode
class Tuple<T> {
  private final T first;
  private final T second;
}

Collection<Char> LCS(char[] a, char[] b) {
  Map<Tuple<Integer>, Integer> table = new HashMap();
  int lcs = LCS(a, b, a.length - 1, b.length - 1, table, table);

  // To find the actual sequence we walk back the table from a.length - 1, b.length - 1
  // If a[i] == b[j] we add the element to the solution.
  // Then we find the next element by finding the next path in the elements, (i - 1, j), (i - 1, j - 1), (i, j - 1)
  // Whenever we find the elements that match we add the element to the solution.
  List<Character> result = new ArrayList<Character>();
  for (Tuple tuple = new Tuple(a.length - 1, b.length - 1); allPositive(tuple); tuple = findNextTuple(tuple, table)) {
    if (a[tuple.getFirst()] == b[tuple.getSecond()]) {
      result.addFirst(a[tuple.getFirst()]);
    }
  }
}

Tuple<Integer> findNextTuple(Tuple<Integer> tuple, Map<Tuple<Integer>, Integer> cache) {
  Tuple<Integer> decrementFirst = decrementFirst(tuple);
  Tuple<Integer> decrementSecond = decrementSecond(tuple);
  Tuple<Integer> decrementAll = decrementAll(tuple);
  int decrementFirstValue = cache.get(decrementFirst);
  int decrermentSecondValue = cache.get(decrementSecond);
  int decrementAllValue = cache.get(decrementAll);
  
  switch(Math.max(Math.max(decrementFirstValue, decrementSecondValue), decrementAllValue)) {
    case decrementFirstValue : 
      return decrementFirst;
    case decrementSecondValue:
      return decrementSecond;
    default:
      return decrementAll;
  }
}

boolean allPositive(Tuple<Integer> tuple) {
  tuple.getFirst() >= 0 && tuple.getSecond() >= 0;
}

Tuple decrementFirst(Tuple<Integer> tuple) {
  return new Tuple(tuple.getFirst() - 1, tuple.getSecond());
}

Tuple decrementSecond(Tuple<Integer> tuple) {
  return new Tuple(tuple.getFirst(), tuple.getSecond() - 1);
}

Tuple decrementAll(Tuple<Integer> tuple) {
  return new Tuple(tuple.getFirst() - 1, tuple.getSecond() - 1);
}

int LCS(char[] a, char[] b, int i, int j, Map<Tuple<Integer>, Integer> cache) {
  if (i == -1 || j == -1)
    return 0;

  Tuple<Integer> tuple = new Tuple(i, j);
  if (cache.containsKey(tuple))
    return cache.get(tuple);

  if (a[i] == b[j]) {
    int result = 1 + LCS(a, b, i - 1, j - 1);
    cache.put(tuple, result);
    return result;
  }
  
  int result = Math.max(LCS(a, b, i - 1, j), LCS(a, b, i, j - 1));
  cache.put(tuple, result);
  return result;
}
```