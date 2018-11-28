Longest increasing sub sequence is defined as <code>LIS(i) = Longest Increasing Subsequence of the input array that ends in and contains element at index i.</code>
<p>
<code>
LIS(i) = 1 + for_all_(k such that a[k] < a[i] and k < i) max(LIS(k))
</code>
</p>

```java
Collection<Integer> LIS(int[] a) {
  Map<Integer, Integer> cache = new HashMap();
  Map<Integer, Integer> predecessor = new HashMap();
  Integer max = null;
  Integer maxSelected = null;

  // Iterate over all the elements and find which index has the longest common
  // subsequence.
  for (int i = 0; i < a.length; i++) {
    int lis = LIS(a, i, cache, predecessor);
    if (max == null || lis > max) {
      max = lis;
      maxSelected = i;
    }
  }
  
  if (max == null)
    return null;

  List<Integer> result = new ArrayList();
  int start;
  // The LIS terminates at a point where the predecessor is the same as the element.
  for (start = maxSelected; start != predecessor.get(start); start = predecessor.get(start)) {
    result.add(start);
  }

  result.add(start);
  Collections.reverse(result);
  return result;
}

int LIS(int[] a, int i, Map<Integer, Integer> cache, Map<Integer, Integer> predecessor) {
  if (cache.containsKey(i))
    return cachge.get(i);
  
  Integer max = null;
  Integer maxSelected = null;
  for (int k = 0; k < i; k++) {
    // For all elements that have a lesser index and a lesser value.
    if (a[k] <= a[i]) {
      Integer lisK = LIS(k);
      // Select the max LIS
      if (max == null || max < lisK) {
        max = lisK;
        maxSelected = k;
      }
    }
  }
  
  int selectedPredecessor = max == null ? a[i] : maxSelected;
  int result = max == null ? 1 : 1 + max;
  predecessor.put(i, selectedPredecessor);
  cache.put(i, result);
  return result;
}
```