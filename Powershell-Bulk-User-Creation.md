[![Banner](https://raw.githubusercontent.com/TrickyDanceMoves/AWS-Azure-IAM-Labs/refs/heads/main/seahawks-banner_1.svg)](https://raw.githubusercontent.com/TrickyDanceMoves/assets/refs/heads/main/seahawks-banner.svg?token=GHSAT0AAAAAADYPGWYPZ7KRQGRYXJI64KUM2OAO4IQ)

Bulk User account Creation with PowerShell in AD (Active Directory)

Mock organization: Seattle Seahawks

By the end of this lab, you will be able to:

- Create a structured CSV file as a user data source
- Write a PowerShell script to read and process CSV data
- Use `net user` to create local Windows accounts programmatically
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