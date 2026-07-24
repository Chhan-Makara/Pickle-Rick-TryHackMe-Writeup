# Pickle-Rick-TryHackMe-Writeup
Pickle Rick TryHackMe Writeup
<br>
[Task 1]-Pickle Rick <br>
<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/ecff382a-e99f-4290-bbfe-d634a7148deb" /> <br>

This Rick and Morty-themed challenge requires you to exploit a web server and find three ingredients to help Rick make his potion and transform himself back into a human from a pickle.<br>

Deploy the lab machine on this task and explore the web application: 10.49.157.227 <br>

Answer the questions below
Question 1-What is the first ingredient that Rick needs?<br>
Step 1: Reconnaissance & Port Scanning <br>
Firstly, I need to scan which port open and I use command nmap -sV 10.49.157.227 <br>
<img width="785" height="220" alt="image" src="https://github.com/user-attachments/assets/fafa9d13-6397-4040-9616-6cda6b7459c8" /> <br>

Step 2: Explore the Web Application <br>
Have 2 ports open,after that we explore the Web application <br>
Open your web browser and navigate to the target IP address http://10.49.157.227:80

Right-click anywhere on the webpage and select View Page Source.

Look through the HTML source code. You will find a comment left behind by one of the developers containing a username. Make a note of it! <br>
<img width="987" height="671" alt="image" src="https://github.com/user-attachments/assets/616f4016-666e-4e9b-80af-c012b1109879" /> <br>
<img width="1000" height="697" alt="image" src="https://github.com/user-attachments/assets/fe8eac6c-32e9-4744-9b8c-ca93f4c8cc02" /> <br>
As seen in the HTML source code on line 32:

Username: R1ckRul3s <br>

Step 3: Directory Enumeration with Gobuster <br>
To find hidden directories or files on the web server, run Gobuster: gobuster dir -u http://10.49.157.227 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt <br>
<img width="604" height="407" alt="image" src="https://github.com/user-attachments/assets/5656b412-53e8-4d30-ae9e-209abcf02322" /> <br>

I try run Gobuster check for PHP files or pages : gobuster dir -u http://10.49.157.227 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php <br>
<img width="617" height="311" alt="image" src="https://github.com/user-attachments/assets/924ee5c4-a951-4cf3-bbcb-305a5d898fbd" /> <br>
After that I try browser http:10.49.157.227/robots.txt <br>
<img width="650" height="219" alt="image" src="https://github.com/user-attachments/assets/c5cf3c8b-2a29-4bdc-a887-e48d8cf30790" /> <br>
Maybe it's password : Wubbalubbadubdub <br>
So I browser http:10.49.157.227/login.php <br>
<img width="802" height="637" alt="image" src="https://github.com/user-attachments/assets/cb300382-5495-47e8-ba5f-41d4fcca7601" /> <br>
Now, enter the credentials you discovered earlier:

Username: R1ckRul3s

Password: Wubbalubbadubdub <br>
<img width="708" height="617" alt="image" src="https://github.com/user-attachments/assets/7e842c4a-1555-43ba-a6c3-98997dd84eb6" /> <br>
I use command ls to find the first ingredient. <br>
<img width="422" height="458" alt="image" src="https://github.com/user-attachments/assets/d6b29c0b-1de5-4c04-bd9b-9c08c3c45818" /> <br>
You see it shows some file like this <br>
<img width="422" height="458" alt="image" src="https://github.com/user-attachments/assets/f9a61595-a730-4f18-a6a4-d64eaa6673a6" /> <br>
Then I type cat Sup3rS3cretPickl3Ingred.txt to execute <br>
<img width="390" height="396" alt="image" src="https://github.com/user-attachments/assets/1585e785-3829-4d15-87d3-689392400f29" /> <br>
Oh no, look at that! The application has blocked the cat command with the message: "Command disabled to make it hard for future PICKLEEEE RICCCKKKK." <br>
<img width="531" height="405" alt="image" src="https://github.com/user-attachments/assets/fec06e6b-8487-442c-8741-7919b1db98e2" /> <br>
Okay, now I try to run command strings Sup3rS3cretPickl3Ingred.txt to execute again! <br>
<img width="399" height="419" alt="image" src="https://github.com/user-attachments/assets/3c5fd352-1546-4e88-9abc-b40cee3b3040" /> <br>
So the first ingredient that Rick needs is: mr. meeseek hair <br>
<img width="330" height="274" alt="image" src="https://github.com/user-attachments/assets/abe4c982-4034-4b01-a5ed-4fc02eeb171b" /> <br>
<img width="330" height="160" alt="image" src="https://github.com/user-attachments/assets/f4d76b8f-73bc-40a4-b71e-29d3a45a1671" /> <br>

Question 2-What is the second ingredient in Rick’s potion? <br>
I try to run strings clue.txt <br>
<img width="343" height="400" alt="image" src="https://github.com/user-attachments/assets/4b2e4370-8100-4ed9-a73e-2e8eff418c3b" /> <br>
Then it shows like this <br>
<img width="525" height="310" alt="image" src="https://github.com/user-attachments/assets/c5178f68-0083-4f96-ae41-0aafb26aa04c" /> <br>
Then I run command ls /home <br> 
<img width="374" height="294" alt="image" src="https://github.com/user-attachments/assets/095fdb95-e050-4645-b3b1-70bbd66088a1" /> <br>
Okay now try to run command ls /home/rick <br>
<img width="314" height="280" alt="image" src="https://github.com/user-attachments/assets/968ad58f-4822-419d-a2f3-a31c53a3d37b" /> <br>
Now I run command strings "/home/rick/second ingredients" <br>
<img width="418" height="292" alt="image" src="https://github.com/user-attachments/assets/692c1e86-cd7f-4d59-9ca1-f81b9e40d386" /> <br>
Very well we got the answer is: 1 jerry tear <br>
<img width="313" height="290" alt="image" src="https://github.com/user-attachments/assets/e6953a82-5d13-4741-85f2-62b730282fa3" />
<img width="340" height="154" alt="image" src="https://github.com/user-attachments/assets/1cc6ee11-ac06-4cb4-8923-3eb958d4ab0e" /> <br>
Question 3-What is the last and final ingredient? <br>
To find the last and final ingredient, we need to check the root user's files or look through the file system using administrative privileges. <br>
try run command sudo ls /root <br>
<img width="318" height="265" alt="image" src="https://github.com/user-attachments/assets/bff208a7-8b84-4155-b213-1463a0c09cfd" /> <br>
<img width="291" height="287" alt="image" src="https://github.com/user-attachments/assets/e72082e9-5b69-46bf-b414-567b50be3197" /> <br>
Final run command sudo strings /root/3rd.txt <br>
<img width="309" height="288" alt="image" src="https://github.com/user-attachments/assets/d8523fb4-6a7a-4df1-9c1d-d227cc2d1326" /> <br>
<img width="323" height="263" alt="image" src="https://github.com/user-attachments/assets/8f232b9d-9fe4-4a84-bc34-8055d94e1b86" /> <br>
Here we go, we got the answer is: fleeb juice <br>
<img width="329" height="149" alt="image" src="https://github.com/user-attachments/assets/fd29c02f-defc-42f2-8984-fa28435f4664" /> <br>















 























