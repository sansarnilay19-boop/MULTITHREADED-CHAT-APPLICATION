# MULTITHREADED-CHAT-APPLICATION

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: NILAY MAHORE

*INTERN ID*: CTIS6023

*DOMAIN*: JAVA PROGRAMMING

*DURATION*: 12 WEEKS

*MENTOR*: NEELA SANTOSH

##The main objective of this task is to develop a Multithreaded Chat Application using Java sockets and multithreading concepts. This project focuses on creating a real-time communication system where multiple users can connect to a server and exchange messages simultaneously. Chat applications are widely used in modern technology, including messaging platforms, customer support systems, gaming applications, and collaboration tools. Through this task, developers will gain practical knowledge of networking, client-server architecture, socket programming, and thread management in Java.

In this task, the application should follow a client-server model. The server acts as the central system responsible for managing communication between connected clients, while the clients represent users participating in the chat. The server continuously listens for incoming client connections, and once a user connects, communication between the server and the client begins. This setup helps developers understand how distributed applications work in real-world environments.

One of the most important features of this project is multithreading. Since multiple users may connect to the chat application at the same time, the server should handle each client independently without interrupting the communication of others. This can be achieved by creating a separate thread for every connected client. Each thread will manage sending and receiving messages for its assigned client. Without multithreading, the server would only be able to communicate with one user at a time, which would make the application inefficient and unrealistic.

The chat application should support real-time message exchange between users. When one client sends a message, the server should receive it and broadcast it to all connected clients instantly. This creates a live communication environment similar to modern messaging applications. The application may also include basic features such as displaying usernames, connection notifications, and exit messages when a user leaves the chat.

Another important part of this task is socket programming. Sockets are communication endpoints that allow data transfer between the client and the server over a network. The server should use a ServerSocket to wait for incoming client requests, while each client should use a Socket object to establish a connection with the server. Once the connection is established, input and output streams are used to send and receive messages. This process gives developers practical experience in network communication using Java.

Proper exception handling is also necessary in this project. Network communication can sometimes fail due to issues such as connection loss, invalid server addresses, or unexpected client disconnections. Therefore, the application should use try-catch blocks to handle exceptions gracefully and ensure the system continues running smoothly even when errors occur.

The deliverable for this task is a fully functional Java chat application with one server and multiple clients communicating in real time. The project should include clear documentation explaining the system architecture, socket communication process, multithreading implementation, and execution steps. Code comments should also be added to improve readability and maintainability.

Overall, this task provides hands-on experience with core Java networking concepts and concurrent programming. It helps developers understand how real-time communication systems are built and how multiple users can interact simultaneously within the same application. By completing this project, learners improve their problem-solving abilities and gain valuable skills that are widely used in modern software development, especially in distributed systems and communication-based applications.

##OUTPUT: <img width="1600" height="900" alt="Image" src="https://github.com/user-attachments/assets/136f71e0-764b-454e-9f52-d36d725a5ff0" />
