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


 
## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
It locks the file while PHP is writing. Other writer must wait. Many users can use the website at same time, so we need it. 
2. What does loadEvents return when the file is damaged? Why not let the error show? 
It returns an empty array. So the page does not crash. Also the error can show private details of our server to the user.
3. Why is the data folder blocked with .htaccess? 
So nobody can open events.json in the browser and see our data. PHP can still read it.
4. What did the test page print for each row? 
|Step|	|Result|
Events before - 6
Next id - 7
Saved with a temporary event - yes
Events while the temporary one exists - 7
findEvent(7) found it - yes
Restored the original list - yes
Events after restoring - 6
5. What would happen to the data if two visitors saved at the same instant without a lock? 
Both can write at same time. The file can become damaged, or the data can get mixed or lost.



## Task 3: list
| Address | Events shown |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |
 
1. What does `use ($category, $when, $q, $today)` do in the filter function? 
It gives these outside variables to the function. Without use, the function cannot see them.
2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?
The format is year-month-day, and month and day always have 2 digits. So the order of text is same as order of dates.
3. Why are the flash messages looked up in an array instead of printed?
So only our own messages can show. If we print $_GET["msg"] directly, a person can put a script in the URL and it will run in the browser. This is XSS attack.
4. Which array functions calculate the statistics?
count(), array_filter(), array_column(), array_sum() and array_count_values().



## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve? 
After the form is saved by POST, the server sends the user to a normal GET page. So when the user presses F5, the form is not sent again and no duplicate event is made.
2. Which function validated the seats? What does it return for "ten"? 
filter_var() with FILTER_VALIDATE_INT. For "ten" it returns false.
3. How is the date validated (two checks)? 
First, it must be a real date in YYYY-MM-DD form. Second, it must not be in the past.
4. What was the message when I changed the category value in DevTools? 
"Choose a category from the list." The value Hacking is not in the CATEGORIES list, so in_array() returns false.
5. Where should text be escaped: when it is saved or when it is printed? Why? 
When it is printed. We save the real text as it is. Different outputs (HTML, CSV, JSON) need different escaping.



## Task 5: delete and export
|Address|	    |Status|	    |What the page shows|
|events.php|	    200	      The events list
|delete.php|       405	      405 Method Not Allowed message
nonexistent.php	    404	      Not Found page
data/events.json	403	      Forbidden page
export.php	        200	      A CSV file is downloaded
 
1. Why must delete use POST? 
A GET link can be opened by mistake, by the browser or by a search bot. Then data is deleted. POST is for actions which change data.
2. What do the two headers in export.php do? 
Content-Type tells the browser this is a CSV file. Content-Disposition tells the browser to download it and gives the file name.
3. Why does delete.php use basename() before unlink()? 
basename() keeps only the file name and removes the folder path. So nobody can delete a file from another folder.
4. What does fputcsv do for a value that contains a comma? 
It puts the value inside double quotes. So it stays in one cell.



 
## Task 6: upload
| Test | Result |
| Normal PNG | 	Saved with a random name, thumbnail shows |
| File over 1 MB | 	Refused, size message, nothing saved |
| fake.jpg (really text) | Refused, "real JPG, PNG or WEBP image" message |
| shell.png (really PHP) | 	Refused, same image message |
 
1. Why is the real type checked with finfo and not with the file name or the browser's type? 
The user can change the file name and the browser type. finfo reads the content inside the file.
2. Why does the file get a random name? 
So a new file does not replace an old file, and a bad file name from the user cannot harm the server.
3. What does .htaccess in uploads protect against?
It blocks PHP files in this folder, so a bad script cannot run. It also stops people from seeing the list of files.
4. Which PHP settings limit upload size? 
upload_max_filesize and post_max_size in php.ini control PHP upload size. upload_max_filesize limits the maximum size of a single uploaded file, while post_max_size limits the total size of the entire POST request (including all files and form data), so post_max_size must be larger than upload_max_filesize. memory_limit should also be at least as large as post_max_size if the script processes the file in memory.



## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
| 1 | 	Added title <img src=x onerror=alert(1)> | Shown as text, no alert | e($ev["title"]) in events.php |
| 2 | Opened events.php?q=<script>alert(1)</script> | Shown as text in search box | e($q) in events.php |
| 3 | Typed delete.php in address bar | 405, no data changed | if ($_SERVER["REQUEST_METHOD"] !== "POST") in delete.php |
| 4 | Sent delete POST with id=abc | "That event does not exist", no data changed | filter_var($_POST["id"], FILTER_VALIDATE_INT) in delete.php |
| 5 | Uploaded 2 MB image | Size message, nothing saved | $file["size"] > 1_000_000 in add.php |
| 6 | Uploaded text file renamed to .png | Image message, nothing saved | finfo and getimagesize() in add.php |
| 7 | Opened data/events.json and uploads/ | 403 for both | data/.htaccess and Options -Indexes in uploads/.htaccess |
| 8 | Opened api/events.php?id=1%20OR%201=1 | 404 with JSON error | filter_var($_GET["id"], FILTER_VALIDATE_INT) in api/events.php |
 
Something I would still improve (hint: CSRF tokens for forms, login for the admin pages, a real database): ...