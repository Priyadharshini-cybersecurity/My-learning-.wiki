# WIRESHARK
            Wireshark is a popular network protocol analyzer used for capturing and analyzing network traffic in real-time.              
            It allows users to inspect network packets, diagnose network issues and enhance cybersecurity by monitoring suspicious activities.

## PURPOSE OF WIRESHARK
            Network Troubleshooting: Identifies network latency, packet loss, and connectivity issues.
            Security Analysis: Detects malicious traffic, unauthorized access, and cyber threats.
            Protocol Analysis: Examines data transfer across various network protocols (TCP, UDP, HTTP, etc.).
            Performance Monitoring: Helps optimize network performance by analyzing traffic flow.

### Steps For The Wireshark Tool       
Step1: Open the Linux terminal & get the root access. 
![wireshark1 1](https://github.com/user-attachments/assets/bd68b076-791e-40cb-942a-fbd32d4bc60d) 

Step2: Type wireshark & you see the wireshark window. Click the interface. [eg:enp0s3]
![wireshark1 2](https://github.com/user-attachments/assets/7fce0290-150e-478c-89a2-f09a2a9b8aa1)

Step3: Wireshark tool capture and analyze the packets in the same network.
![wireshar1 3](https://github.com/user-attachments/assets/f379b88e-4d25-495e-9a94-439ad275425e)

Step4: Go to your browser and search any vulnerable website.
       Just login the website. Don't save the username and password.
![wireshark1 4](https://github.com/user-attachments/assets/aad7d496-7e48-44ed-b763-fd83e7d35442)

Step5: Go to the wireshark window and type http.request.method=="POST".
       You get the post requests in the website. You see the login username&password. 
![wireshark1 5](https://github.com/user-attachments/assets/ccce7de4-4f1c-4d09-aae4-8508b128d8fb)

Step6: Type http.request.method=="GET".
       You get the source&destination IP address and protocol,length,info
![wireshark1 6](https://github.com/user-attachments/assets/468b71d5-ef47-48f2-bd3b-4f49693909e7)






 