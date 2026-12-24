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

## Task 3: list
| Address | Events shown |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

1. What does `use ($category, $when, $q, $today)` do in the filter function? It imports those outer variables into the closure's scope so the callback function can read them.
2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work? Because ISO 8601 format (YYYY-MM-DD) puts the largest unit first and pads with zeros, so alphabetical order matches chronological order.
3. Why are the flash messages looked up in an array instead of printed? To whitelist allowed messages and prevent Cross-Site Scripting (XSS) if someone puts HTML or JS in the ?msg= query string.
4. Which array functions calculate the statistics? count(), array_filter(), array_sum(), array_column(), and array_count_values().
## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve? After a successful POST, the server redirects to a GET page so pressing F5 only reloads the GET page instead of resubmitting the form and creating duplicate events.
2. Which function validated the seats? What does it return for "ten"? filter_var() with FILTER_VALIDATE_INT and min/max range options. It returns false for "ten".
3. How is the date validated (two checks)? First, DateTimeImmutable::createFromFormat("!Y-m-d", $old["date"]) verifies it is a real date matching YYYY-MM-DD. Second, it checks that the date is not earlier than today.
4. What was the message when I changed the category value in DevTools? "Choose a category from the list."
5. Where should text be escaped: when it is saved or when it is printed? Why? When it is printed (with e()). Storing raw data keeps it clean and accurate for other outputs like CSV or JSON, while escaping on output prevents XSS in HTML.
## Task 5: delete and export
| Address | Status | What the page shows |
| events.php | 200 | The full events list with filters and statistics |
| delete.php (typed in the address bar) | 405 | "405 Method Not Allowed: use the Delete button on the events page." |
| nonexistent.php | 404 | Apache Not Found error page |
| data/events.json | 403 | Forbidden (blocked by .htaccess) |
| export.php | 200 | Downloads events-YYYY-MM-DD.csv file |

1. Why must delete use POST? Because GET links can be prefetched by browsers, crawled by search engines, or embedded maliciously. Actions that change or delete data must use POST.
2. What do the two headers in export.php do? Content-Type tells the browser the response is a UTF-8 CSV file, and Content-Disposition: attachment tells it to download the file with the given filename instead of displaying it.
3. Why does delete.php use basename() before unlink()? To strip any directory traversal characters (like ../) and ensure only a file inside the uploads/ folder can be deleted.
4. What does fputcsv do for a value that contains a comma? It automatically wraps the value in double quotes so spreadsheets treat it as a single cell.
## Task 6: upload
| Test | Result |
| Normal PNG | Accepted, saved with a random name, thumbnail shown |
| File over 1 MB | Rejected: "The poster must be smaller than 1 MB." |
| fake.jpg (really text) | Rejected: "The poster must be a real JPG, PNG or WEBP image." |
| shell.png (really PHP) | Rejected: "The poster must be a real JPG, PNG or WEBP image." |

1. Why is the real type checked with finfo and not with the file name or the browser's type? Because users can rename any file (like .php or .txt) to .jpg/.png and spoof the browser's MIME type. finfo inspects the actual file content.
2. Why does the file get a random name? To prevent path traversal attacks (like ../../index.php), avoid overwriting existing files, and hide original filenames.
3. What does .htaccess in uploads protect against? It blocks execution of PHP/script files inside the uploads folder and disables directory listing (Options -Indexes).
4. Which PHP settings limit upload size? upload_max_filesize and post_max_size in php.ini.