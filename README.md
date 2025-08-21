# python-cheatsheet

## SETUP ERROR

- #### **Python Not found when calling on CMD or GIT BASH**

  1. **Add Python path in the USER ENVIRONMENT VARIABLES PATH**

     eg. ***C:\Users\\{User}\AppData\Local\Programs\Python\Python313***  and ***C:\Users\{User}\AppData\Local\Programs\Python\Python313\Scripts***

  2. **Fix the Path in Bash**

     ```bash
     export PATH="/c/Users/{User}/AppData/Local/Programs/Python/Python313/:/c/Users/{User}/AppData/Local/Programs/Python/Python313/Scripts/:$PATH"
     ```

     

- #### **Python Opening Microsoft Store when called**

  1. **Disable App Execution Aliases for Python**
     1.  Press Windows key, type: App execution aliases and open the setting page.
     2. On that page, find python.exe and python3.exe toggles.
     3. Turn OFF both of these toggles. This disables the Microsoft Store shortcut that hijacks the python command.


