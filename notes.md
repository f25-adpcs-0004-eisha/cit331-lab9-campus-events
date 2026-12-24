# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? It leaves a gap in the numeric keys; it does not renumber them (e.g., keys stay 0 and 2).
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? Because array_filter() preserves the original array keys. Wrap the result in array_values() to get a fresh 0-indexed list.
3. What is the PHP equivalent of JavaScript's map, filter and reduce? array_map(), array_filter(), and array_reduce().
4. What does usort need as its second argument, and what does <=> return? usort() needs a comparison callback function. The spaceship operator <=> returns -1 if left < right, 0 if equal, and 1 if left > right.
5. Why is an array of records the same shape as JSON? Because a JSON array of objects maps directly to a PHP indexed array of associative arrays when decoded with json_decode($json, true).
## Task 2: storage
1. What does LOCK_EX do and why does a web application need it? LOCK_EX acquires an exclusive lock while writing to the file so two requests cannot write at the same moment and corrupt the data.
2. What does loadEvents return when the file is damaged? Why not let the error show? It returns an empty array []. We avoid showing raw errors to users so internal details are not exposed and the site does not crash.
3. Why is the data folder blocked with .htaccess? To prevent anyone from directly downloading data/events.json through a browser (returns 403 Forbidden).
4. What did the test page print for each row? Before: 6, Next id: 7, Saved: yes, During: 7, Found: yes, Restored: yes, After: 6.
5. What would happen to the data if two visitors saved at the same instant without a lock? One write could overwrite the other (lost data) or interleave bytes and corrupt the JSON file.