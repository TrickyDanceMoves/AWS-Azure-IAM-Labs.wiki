[(AWS) User MFA Configuration - Hard-Token via Yubico Authenticator application.pdf](https://github.com/user-attachments/files/25725631/AWS.User.MFA.Configuration.-.Hard-Token.via.Yubico.Authenticator.application.pdf)

### AWS MFA Setup – Yubico Authenticator Setup


**Used applications**
1.	IAM
2.	Yubico Authenticator

**Part 1 - Identity Setup via Identity Access Manager application (IAM)**
•	Navigate within the AWS Console to the "IAM" application.
•	Create and define a user that will have access to AWS.
•	Assign user to groups/roles with attached policies.

**Part 2 – User MFA Configuration**
•	Open the newly created user profile from within the IAM Dashboard to view individual properties.
 
<img width="1024" height="482" alt="image" src="https://github.com/user-attachments/assets/25f058f7-13cc-4deb-923b-0f407f8e05e3" />


•	Select the "Security Credentials" tab.

<img width="789" height="337" alt="image" src="https://github.com/user-attachments/assets/87e65f8b-9f4c-4298-bed1-2b4139058984" />
 

•	Scroll down to the "Multi-factor authentication (MFA) section.
•	Select "Assign MFA Device".

 <img width="752" height="139" alt="image" src="https://github.com/user-attachments/assets/fbcd532d-3b6c-4f4c-abfb-13a081fd7de9" />

•	Specify device name/type (for this scenario, use "Authenticator App") 

<img width="750" height="581" alt="image" src="https://github.com/user-attachments/assets/2b821a03-2023-45ca-bf03-75335e6dddc9" />

•	Put your Yubico Authenticator application window and your AWS QR Code beside each other.
•	Select "Add Account" on the Yubico Authenticator application

<img width="750" height="409" alt="image" src="https://github.com/user-attachments/assets/15fd0996-9f98-41d5-b93e-c7481af01fed" />

•	Select Scan QR Code. The fields should automatically populate, then click save.
 
<img width="750" height="380" alt="image" src="https://github.com/user-attachments/assets/319e9a77-d055-4d45-9417-b675ebe13571" />


•	AWS will confirm that the MFA Device has been assigned. You can view this in the users MFA settings.
(1. Virtual type is application-based MFA. 2. You can see the device name in the key's identifier.)

<img width="750" height="275" alt="image" src="https://github.com/user-attachments/assets/210e96bd-33e2-4c25-b051-2ba9d9085abe" />
 

•	Validating the key is important if possible. After signing out and back into the AWS console the user will now need a Username/Password + MFA to regain access.
 Using the Yubico Authenticator Application and the Physical Hard-Token.
<img width="750" height="400" alt="image" src="https://github.com/user-attachments/assets/c160530c-5a1d-49f9-8de5-89500bacaeee" />


<img width="300" height="353" alt="image" src="https://github.com/user-attachments/assets/877d2cb1-1b9c-4ff3-a6b5-5d34be2e1d86" />

 
