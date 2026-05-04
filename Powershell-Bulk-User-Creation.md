PowerShell Bulk User Creation

![alt](https://raw.githubusercontent.com/TrickyDanceMoves/assets/refs/heads/main/seahawks-banner.svg?token=GHSAT0AAAAAADYPGWYPZ7MR54CTEFP3HOBE2OAO6DQ)

Bulk user account creation with PowerShell using local Windows accounts.
Mock organization: Seattle Seahawks

Goals of this lab

Create a structured CSV file as a user data source
Write a PowerShell script to read and process CSV data
Use net user to create local Windows accounts via PowerShell
Verify and clean up accounts after creation


Note: This lab creates local Windows accounts using net user, not domain-joined Active Directory accounts. If you open Active Directory Users and Computers (ADUC) and do not see these accounts, that is expected. Local accounts live on the machine itself, not on a domain controller.


Step 1 — Create the CSV data source
The CSV file acts as your user data source. Each row represents one user and includes their first name, last name, username, password, and department.
The CSV follows this structure:
FirstName,LastName,Username,Password,Department
The script in Step 2 will generate this file automatically, so no manual file creation is needed.

Step 2 — Generate the CSV with PowerShell
Open PowerShell (64-bit) as Administrator and run the following command. This generates the CSV file and saves it to C:\seahawks.csv.
powershell@"
FirstName,LastName,Username,Password,Department
Geno,Smith,gsmith,P@ssw0rd123,Offense
DK,Metcalf,dkmetcalf,P@ssw0rd123,Offense
Tyler,Lockett,tlockett,P@ssw0rd123,Offense
Abe,Lucas,alucas,P@ssw0rd123,Offense
Bobby,Wagner,bwagner,P@ssw0rd123,Defense
Jordyn,Brooks,jbrooks,P@ssw0rd123,Defense
Devon,Witherspoon,dwitherspoon,P@ssw0rd123,Defense
Quandre,Diggs,qdiggs,P@ssw0rd123,Defense
Jason,Myers,jmyers,P@ssw0rd123,SpecialTeams
Michael,Dickson,mdickson,P@ssw0rd123,SpecialTeams
"@ | Out-File -FilePath "C:\seahawks.csv" -Encoding UTF8
Verify the file was created correctly by running:
powershellImport-Csv "C:\seahawks.csv" | Format-Table
You should see a formatted table of all 10 players in the terminal.

Step 3 — Import the Active Directory module
Before running any AD-related commands, load the Active Directory module so PowerShell can interact with AD systems.
powershellImport-Module ActiveDirectory

Note: If this command returns an error, the RSAT (Remote Server Administration Tools) AD module may not be installed on your machine. For this lab using net user, the module is not strictly required, but it is good practice to load it when working in an AD environment.


Step 4 — Simulate the script before running it
Before creating any accounts, do a dry run to verify the CSV is being read correctly and the data looks right. This avoids mistakes and is a good habit before running any script that modifies the system.
powershellImport-Csv "C:\seahawks.csv" | ForEach-Object {
    Write-Host "Would create: $($_.Username) | $($_.FirstName) $($_.LastName) | Dept: $($_.Department)"
}
Expected output:
Would create: gsmith | Geno Smith | Dept: Offense
Would create: dkmetcalf | DK Metcalf | Dept: Offense
Would create: tlockett | Tyler Lockett | Dept: Offense
...
If all 10 rows appear correctly, proceed to Step 5.

Step 5 — Run the account creation script
This script reads each row in the CSV and creates a local Windows account for each user. It prints a green success message for each account created, or a red error message if something goes wrong.
powershellImport-Csv "C:\seahawks.csv" | ForEach-Object {
    try {
        net user $_.Username $_.Password /add /fullname:"$($_.FirstName) $($_.LastName)" /comment:$_.Department
        net localgroup Users $_.Username /add
        Write-Host "Created: $($_.Username) ($($_.FirstName) $($_.LastName))" -ForegroundColor Green
    }
    catch {
        Write-Host "Failed: $($_.Username) - $_" -ForegroundColor Red
    }
}
How it works
The try block attempts to create each account. If successful, it also adds the user to the local Users group and prints a confirmation. The catch block intercepts any failures and prints the error to the console so you can see exactly what went wrong without the script stopping entirely.

Tip: If you see a red error saying the account already exists, the account was created in a previous run. You can safely ignore it, or delete the account with net user [username] /delete and run the script again.


Step 6 — Verify the accounts were created
After the script completes, confirm all accounts exist on the machine.
List all local users:
powershellnet user
Inspect a specific account in detail:
powershellnet user gsmith
This shows the account's full name, comment (department), password settings, group memberships, and last login time.
Check all Seahawks accounts at once:
powershellImport-Csv "C:\seahawks.csv" | ForEach-Object {
    $result = net user $_.Username 2>&1
    if ($result -match "User name") {
        Write-Host "$($_.Username) - EXISTS" -ForegroundColor Green
    } else {
        Write-Host "$($_.Username) - NOT FOUND" -ForegroundColor Red
    }
}
All 10 usernames should return green.

Step 7 — Secure the passwords (coming soon)
Plain text passwords in a CSV are a security risk. The next revision of this lab will cover converting passwords to secure strings and storing credentials in a secrets vault rather than in the file itself.

Step 8 — Enable accounts and set password reset on first login (coming soon)
This step will cover putting accounts into a usable state for live environments, including forcing a password change on first login.

Additional steps (optional)

Add users to additional security or distribution groups
Set additional attributes such as tenure or active status


Friendly documentation for hobby labs. More coming soon.![banner](https://raw.githubusercontent.com/TrickyDanceMoves/assets/refs/heads/main/seahawks-banner.svg?token=GHSAT0AAAAAADYPGWYPZ7MR54CTEFP3HOBE2OAO6DQ)
Bulk User account Creation with PowerShell in AD (Active Directory)

Mock organization: Seattle Seahawks

Goals of this lab

- Create a structured CSV file as a user data source
- Write a PowerShell script to read and process CSV data
- Use `net user` to create local Windows accounts via Powershell
- Verify and clean up accounts after creation

Step Breakdown
1. Create a CSV file with required user fields (name, username, password, OU, etc.)
- Listing all individual/coaching staff names, standardize a username structure, initial password and company specifics.

Use the following command in a structure like below
FirstName,LastName,Username,Password,Department

Script should look similar to Step 2.

2. Open PowerShell with appropriate admin privileges
Powershell 64bit with Administrative Privelege

Run command to automatically generate CSV rather than import.

```powershell
@"
FirstName,LastName,Username,Password,Department
Geno,Smith,gsmith,P@ssw0rd123,Offense
DK,Metcalf,dkmetcalf,P@ssw0rd123,Offense
Tyler,Lockett,tlockett,P@ssw0rd123,Offense
Abe,Lucas,alucas,P@ssw0rd123,Offense
Bobby,Wagner,bwagner,P@ssw0rd123,Defense
Jordyn,Brooks,jbrooks,P@ssw0rd123,Defense
Devon,Witherspoon,dwitherspoon,P@ssw0rd123,Defense
Quandre,Diggs,qdiggs,P@ssw0rd123,Defense
Jason,Myers,jmyers,P@ssw0rd123,SpecialTeams
Michael,Dickson,mdickson,P@ssw0rd123,SpecialTeams
"@ | Out-File -FilePath "C:\seahawks.csv" -Encoding UTF8

Step Notes:
The CMD "Out-File -Filepath" specifies where the CSV file will be exported to.

Check CSV in Powershell with
Import-Csv "C:\seahawks.csv" | Format-Table
```
You should see a formatted table of all 10 players in the terminal.

Step Notes:
The CMD "Out-File -Filepath" specifies where the CSV file will be exported to.

3. Import the Active Directory module
Module that allows Powershell to interact with AD systems


4. Import the CSV file into PowerShell
- This will read the full names, username, password and company specifics from the CSV to Powershells CMD Prompt.

We should always simulate what the script would do with the "What if" or "Would create" argument.
Once ran a output should be structured based on the CSV details.

```powershell
Import-Csv "C:\seahawks.csv" | ForEach-Object {
    Write-Host "Would create: $($_.Username) | $($_.FirstName) $($_.LastName) | Dept: $($_.Department)"
}
```

**Expected output:**
```
Would create: gsmith | Geno Smith | Dept: Offense
Would create: dkmetcalf | DK Metcalf | Dept: Offense
```
5. Run the actual script
- Function allows Powershell to read the rows in the CSV's and operate with the data with the AD Module.

Run the following script to create all 10 accounts. The script will print a green success message for each account created, or a red error message if something goes wrong.

```
powershell
Import-Csv "C:\seahawks.csv" | ForEach-Object {
    try {
        # Create the local user account
        net user $_.Username $_.Password /add /fullname:"$($_.FirstName) $($_.LastName)" /comment:$_.Department

        # Add user to the local Users group
        net localgroup Users $_.Username /add

        Write-Host "Created: $($_.Username) ($($_.FirstName) $($_.LastName))" -ForegroundColor Green
    }
    catch {
        Write-Host "Failed: $($_.Username) - $_" -ForegroundColor Red
    }
}
```

**Tip:** If you see a red error that says the account already exists, that means the account was already created in a previous run. You can safely ignore it or delete the account and try again.

**Tip#2** Try and Catch commands are both in use. The try command probes and created the account as an object in the AD. The catch command will monitor actions performed and will write to the console if the user creation fails.

6. Confirm New AD Users
- cmdlet that verifies the user on the Active Directory

After the script completes, confirm all accounts were created successfully.

**List all local users on the machine:**

```powershell
net user
```

**To inspect a specific account in detail:**

```powershell
net user gsmith
```

This shows the account's full name, comment (department), password settings, group memberships, and last login time.

**Check all Seahawks accounts at once:**

```powershell
Import-Csv "C:\seahawks.csv" | ForEach-Object {
    $result = net user $_.Username 2>&1
    if ($result -match "User name") {
        Write-Host "$($_.Username) - EXISTS" -ForegroundColor Green
    } else {
        Write-Host "$($_.Username) - NOT FOUND" -ForegroundColor Red
    }
}
```

All 10 usernames should return green.

7. Convert plain text passwords to secure strings
- Hardens the security of the CSV, often stored in a secrets vault (due to exposed passwords).

8. Enable accounts and set initial password to reset upon login.
- Put the accounts into usable condition into live-production.

Additional steps:
(Optional) Add users to additional security or distribution groups
(Optional) Set additional attributes (Tenure, Active Status)


Will add to this wiki!