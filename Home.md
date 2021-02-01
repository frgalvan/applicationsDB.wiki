# Functionality of applicationsDB:

## 1. Search by company name
<p>
  <img src="https://github.com/frgalvan/applicationsDB/blob/main/venv/img3.png" width="500px" align="middle"/>
</p>

Unfortunately, the current implementation requires the spelling be verbatim.  I'd like to add the ability to autocomplete/ search by similarity (vs. specific string matching)

## 2. New submission
<p>
  <img src= "https://github.com/frgalvan/applicationsDB/blob/main/venv/img4.png" width="500px" align="middle"/>
</p>

This is how the DB is populated.

_Note: There is no error checking. So if you enter a "New submission" without first checking if that company already has table entry, you will overwrite the original entry._

## 3. Application denied

<p float="left" >
  <img src= "https://github.com/frgalvan/applicationsDB/blob/main/venv/img5.png" width="500px" />
  <img src= "https://github.com/frgalvan/applicationsDB/blob/main/venv/img6.png" width="500px" />
</p>


This was the first addition to the program's initial version.  When a company responded with the closure of denial, I had to manually set the entry's `is_denied` attribute to "true" using SQLite alone. I decided to add this functionality to my program for convenience.

## 4. Show all pending applications

<p float="left">
  <img src= "https://github.com/frgalvan/applicationsDB/blob/main/venv/img7.png" width="500px" align="middle"/>
  <img src= "https://github.com/frgalvan/applicationsDB/blob/main/venv/img8.png" width="570px" align="middle"/>
</p>

As my DB expanded, I found myself frequently querying the entire table.   I decided Python should handle that too.  This wasn't as straight-forward as I assumed since there wasn't a way to set `.mode`  and  `.headers` options for the SQLite query via Python (at least, I couldn't figure out how to do it).  The solution was to manually format and print the query's results. When the user selects this option, a sub-menu prompts them to choose between sorting their table by `company_name` or `date_applied`.  I added a number identifier to the output for enhanced readability.

## 5. Show today's submissions

<p>
  <img src= "https://github.com/frgalvan/applicationsDB/blob/main/venv/img9.png" width="500px" align="middle"/>
</p>

Similar to the previous option, I was often querying the given day's submissions.  Using the `datetime` import, I was able to extract the current date from the system, which I properly formatted for its use in the query.

## 6. Number of applications so far

<p>
  <img src= "https://github.com/frgalvan/applicationsDB/blob/main/venv/img10.png" width="500px" align="middle"/>
</p>

This one was a bit of a throw-away because the option to query all pending submissions inherently provides the count thanks to the numbers I added to that output. However, this function differs such that it counts _all_ applications in the DB, not just those which have not been denied.