# For Windows

Install Anaconda from:

http://continuum.io/downloads

Install GitHub for Windows from:

https://windows.github.com/

(the installer will open up a GitHub GUI. Once the installation progress bar in the taskbar is full, you can close that)

Install psycopg2 for Windows from:

http://www.stickpeople.com/projects/python/win-psycopg/

(make sure to select Python 2.7, and the correct architecture (32 or 64 bit depending on what version of Windows you are running))

Now open the Git Powershell. You will be in your `Documents\GitHub` directory.

In the Git Powershell, run the following command:

```
git clone https://github.com/joefutrelle/domdb.git
```

This will create a directory `Documents\GitHub\domdb`.

Use a text editor to edit the file in that directory called db.py to contain the proper database connection parameters (hostname, username, password)

In the Git Powershell, change directories to the `domdb` directory

```
cd domdb
```

Now run the command line. Specify "neg" or "pos" depending on the ion mode.

```
python cli.py neg
```

You should see a prompt like this:

```
1234 metabolites in database
DOMDB v1
domdb>
```

You can now run domdb commands.
