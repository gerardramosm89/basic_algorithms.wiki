### Below is an iterative approach that returns the index of the key that is trying to be found

```javascript
var arr = [1,10,20,47,59,63,75,88,99,107,120,133,155,162,176,188,199,200,210,222];

var bsearch = function(arr, key, low, high){
  while (low <= high){
    var mid = low + Math.floor((high - low)/2);
    if ( arr[mid] === key ) {
      return mid;
    }
    if ( key > arr[mid] ){
      low = mid + 1;
    } else if ( key < arr[mid] ) {
      high = mid - 1;
    }
  }
  return -1;
};

console.log("Final value of mid is: ", bsearch(arr, 47, 0, arr.length - 1));

```

<h2>Below is a recursive approach</h2>
```javascript

var arr = [1,10,20,47,59,63,75,88,99,107,120,133,155,162,176,188,199,200,210,222];

var bsearch = function(arr, key, low, high){
  
  let mid = low + (Math.floor((high - low) / 2));
  console.log("Current mid is: ", mid);
  if (arr[mid] === key) {
    return mid;
  }
  if (key > arr[mid]) {
    return bsearch(arr, key, (mid + 1), high);
  }
  if (key < arr[mid]) {
    return bsearch(arr, key, low, (mid - 1));
  }
};

console.log("Final value of mid is: ", bsearch(arr, 47, 0, arr.length - 1));
```