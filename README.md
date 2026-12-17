# Project-Web-Application-Penetration-Testing-Command-Injection

## 1. Project overview
Project title: Web Application Penetration Testing – Command Injection Using DVWA

### Objective : 
Identify and understand how an attacker could execute unauthorized operating-system commands through an insecure web application.

#### Tools required
| Tool | Purpose |
|---|---|
| Kali Linux | Testing Environent |
| DVWA | Vulnerable web application |
| Apache | Web server |
| MySQL/MariaDB | Database |
| Burp Suit | Intercept HTTP request |
| Firefox | Access DVWA |

## Lab Architecture

This diagram shows how the Kali Linux machine connects to Burp Suite, DVWA, and the local Linux environment during penetration testing.

```mermaid
flowchart TD
    A["Kali Linux<br/>Penetration testing machine"]
    B["Burp Suite / Firefox<br/>HTTP request and response testing"]
    C["DVWA Web Application<br/>Command Injection vulnerability lab"]
    D["Local Linux Environment<br/>Controlled command execution"]

    A --> B
    B --> C
    C --> D

    style A fill:#101827,stroke:#334155,color:#ffffff
    style B fill:#002b1c,stroke:#166534,color:#ffffff
    style C fill:#332000,stroke:#a16207,color:#ffffff
    style D fill:#190d2d,stroke:#6b21a8,color:#ffffff
```


## Step 1 : Setup Metasploit and DVWA

Before strting penetration testing, we need to set up our lab environment.

In this step, we will,

* Install and prepare Metasploit.
* Set up DVWA.
* Open DVWA in a web browser.

<img width="798" height="437" alt="image" src="https://github.com/user-attachments/assets/03bb6d5c-511c-42e0-a5bc-c8ef2834fe04" />

<img width="1363" height="519" alt="image" src="https://github.com/user-attachments/assets/66c76921-6897-45df-9d8a-c62f48753ba3" />

<img width="1362" height="524" alt="image" src="https://github.com/user-attachments/assets/b16a9eae-ff51-4e94-af41-b3b872fec481" />

## Step 2 : Launch DVWA on Low-Level Command Injection
Identify and exploit a low-level command injection vulnerability.

<img width="592" height="456" alt="image" src="https://github.com/user-attachments/assets/f255a524-ed5c-4789-a1c8-3ce9963a4726" />

<img width="600" height="458" alt="image" src="https://github.com/user-attachments/assets/b6f80dcb-4f1b-4825-a2aa-3151a2df3076" />


A) Test a Valid IP Address:

Input http://192.168../ and submit the form. Observe the response from the application.

<img width="599" height="450" alt="image" src="https://github.com/user-attachments/assets/a854a207-302f-4024-bc14-c379a1e4ed7a" />

B) Inject a Malicious Command:

Now, use the following payload: target_ip ; whoami ; cat /etc/passwd

<img width="646" height="456" alt="image" src="https://github.com/user-attachments/assets/be7ab355-3afd-433e-98f3-32827ada81bf" />

C) Review and Impact What information was returned? Discuss the implications of this vulnerability.

## Step 2 : Medium-Level Command Injection

A) Test a Valid IP Address: Input http://192.168.1.104/ and submit the form. Observe the response from the application.

B) Set the security level to medium

<img width="603" height="449" alt="image" src="https://github.com/user-attachments/assets/9aef9b5a-8638-4fe7-9fab-f40e1ef2e694" />

C) Bypass Input Restrictions:

Use the following payload: target_ip | whoami Submit the form and observe the result.

<img width="604" height="453" alt="image" src="https://github.com/user-attachments/assets/012ec93c-4e2e-4032-b6bd-75e8ef7a52df" />

D) Review and Impact How did you bypass the input restrictions? What does this say about the security of the application?

## Step 3 : High-Level Command Injection

A) Test a Valid IP Address: Input http://target_ip/ and submit the form. Observe the response from the application.

B) Set the security level to HIGH

<img width="602" height="454" alt="image" src="https://github.com/user-attachments/assets/09bf1c49-5b5a-4b8a-abe3-63466557ae59" />

C) Bypass Input Restrictions: Use a Different Payload:

Test the following command: target_ip | whoami Submit and check the response.

<img width="602" height="453" alt="image" src="https://github.com/user-attachments/assets/d315bc35-ad97-4f90-b6b3-532f975112de" />

D) Review and Impact Did this command execute successfully? Explain why or why not, considering the input sanitization in place.

## LAB REPORT

Exercise 1 (Low Security):

What you saw: The server blindly ran whatever you typed without checking anything.

Why it matters: It proves that zero security lets anyone take over the app instantly.

Exercise 2 (Medium Security):

What you saw: The app tried to block certain words or characters, but you found a loophole to make it work anyway.

Why it matters: It shows that blocking a few "bad words" (blacklisting) isn't enough to stop a clever attacker.

Exercise 3 (High Security):

What you saw: The app used much tighter rules, forcing you to use advanced tricks or alternative commands to bypass them.

Why it matters: It proves that even strict filters can fail if the app is still trying to clean dirty input instead of avoiding system commands altogether.

## Conclusion

This project demonstrates the importance of protecting web applications against OS Command Injection. Testing different security levels helps understand the impact of insecure input handling and the importance of secure coding practices.
Take note of the importance of input validation and sanitization to secure applications against such attacks.

