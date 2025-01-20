# Scanning
Get `username`'s `friends` and their friends from `facebook` service using `fb` session and save to `FacebookDB` database (max scrolls of the list 3 and limit scanning to 5 users):
```
python3 scan.py username facebook FacebookDB friends --session fb --depth 2 --max-scrolls 3 --limit 5
```

# Generate graph
```
python3 database.py FacebookDB --generate
```

Now you can open database folder `user_data/Databases/FacebookDB/` in Obsidian as a vault and see the graph of connections.\
You can run scanning multiple times (for different users) to make your database even larger.
