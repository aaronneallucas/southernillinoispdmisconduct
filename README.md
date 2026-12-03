# The Misconduct Files

A news app for a database of police misconduct records in Southern Illinois, built from Illinois Freedom of Information Act requests. Readers can search officers, filter by agency, year, complaint type and verdict, and open each record's source documents on the Internet Archive.

It is a static site: one `index.html` page that reads two CSV files. There is nothing to install or build.

## Updating the data

Replace either file in `data/` and commit. The site picks up the change on its next deploy.

**`data/incidents.csv`** has one row per officer named in a complaint, with these columns:

| Column | Notes |
| --- | --- |
| Incident ID (internal) | e.g. `000058`. Repeats when one incident names several officers |
| Link (internal) | Internet Archive link to the source documents; may be blank |
| Date (internal) | `YYYY-MM-DD`, or `YYYY-MM` if only the month is known |
| Date | HTML link version of the date (not used by the app) |
| Location | Town, or `Unknown` |
| Agency | e.g. `Marion PD` |
| Officer | Name; another name the records use goes in parentheses, e.g. `John Baker (Tyson Baker)` |
| Complaint type | One of: Neglect of duty, Attendance and time, Police vehicle, Use of force, Harassment or wrongful arrest, Conduct unbecoming, Policy violation, Workplace misconduct |
| Verdict | Improper conduct, Proper conduct, or Not investigated. A note in parentheses is shown under the verdict |
| Discipline | Free text |
| Description | Two to four neutral sentences drawn only from the records |

**`data/requests.csv`** has one row per agency asked for records, including refusals. The app reads the Agency, Date filed, Date of response, Status, Exemptions cited, Officer complaints in database and Notes columns. An agency with Status `Denied` also appears in the agency chart as "Records request denied".

## Publishing on GitHub Pages

1. Push this folder to the root of a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Previewing locally

The page loads its CSV files over the web, so opening `index.html` straight from disk will not work. From this folder run:

```
python3 -m http.server
```

then open http://localhost:8000.

## Before publishing new records

- Black out private details in source documents before uploading them to the Internet Archive: dates of birth, employee or certification ID numbers, home addresses, and the names of complainants, witnesses and minors.
- Leave out complaints still under investigation.
- Give officers a chance to respond before their records go live.
