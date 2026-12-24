# Lab 9 notes
 
## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? 
It leaves a gap. The value is removed, but other keys do not change their number. For example, if we remove key 1, then keys are 0 and 2.
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? 
array_filter keeps the old keys. The events with 50 or more seats were at position 2, 3 and 4. To get new keys 0, 1, 2 we use array_values().
3. What is the PHP equivalent of JavaScript's map, filter and reduce? 
array_map(), array_filter() and array_reduce().
4. What does usort need as its second argument, and what does <=> return? 
It needs a function which compares two items. <=> returns -1 if left is smaller, 0 if both are same, and 1 if left is bigger.
5. Why is an array of records the same shape as JSON? 
JSON is also a list of objects, and every object has keys and values. In PHP it is a list of associative arrays. So they look same.