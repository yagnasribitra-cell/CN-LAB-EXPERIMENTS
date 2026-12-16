# 🌐 Computer Networks Lab Experiments

A collection of **Computer Networks laboratory experiments implemented using Python**. This repository demonstrates important networking concepts through practical programs using socket programming and client-server communication.

## 📌 About the Project

This project contains Python-based Computer Networks experiments developed as part of academic laboratory practice.

The experiments demonstrate how computers communicate over a network using different protocols such as DNS, TCP, and UDP.

## 🎯 Objectives

- Understand basic computer networking concepts.
- Learn client-server architecture.
- Implement socket programming using Python.
- Understand DNS name resolution.
- Explore TCP and UDP communication.
- Learn how data is transferred between clients and servers.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Socket Programming | Network communication |
| DNS | Domain name resolution |
| TCP | Reliable data transmission |
| UDP | Connectionless data transmission |
| VS Code | Code development |
| Git & GitHub | Version control and storage |

## 📂 Project Structure

```text
CN-LAB-EXPERIMENTS/
│
├── DNS_client.py
├── DNS_server.py
│
├── TCP_client.py
├── TCP_server.py
│
├── UDP_client.py
├── UDP_server.py
│
├── CN outputs/
├── received_files/
│
└── README.md
```

## 🧪 Experiments

### Experiment 1: DNS Client-Server Communication

**Description:**

This experiment demonstrates Domain Name System (DNS) communication using Python socket programming.

**Working Process:**
1. The client enters a domain name.
2. The client sends the domain name to the server.
3. The server receives the domain name.
4. The server performs DNS resolution.
5. The server sends the IP address information to the client.
6. The client displays the response.

**Concepts Learned:** DNS, domain name resolution, sockets, and client-server communication.

### Experiment 2: TCP Client-Server Communication

**Description:**

This experiment demonstrates communication between a client and a server using the Transmission Control Protocol (TCP).

**Working Process:**
1. The server starts and waits for a client connection.
2. The client connects to the server.
3. The client sends data to the server.
4. The server receives and processes the data.
5. The server sends a response to the client.

**Concepts Learned:** TCP protocol, reliable communication, connection-oriented services, and data transmission.

### Experiment 3: UDP Client-Server Communication

**Description:**

This experiment demonstrates data transmission between a client and a server using the User Datagram Protocol (UDP).

**Working Process:**
1. The server starts and waits for incoming data.
2. The client sends a message to the server.
3. The server receives the message.
4. The server processes the received data.
5. The server sends a response to the client.

**Concepts Learned:** UDP protocol, connectionless communication, datagrams, and socket programming.

## ⚙️ Requirements

- Python 3 installed.
- Visual Studio Code or any Python editor.
- Basic knowledge of Python.
- Two terminal windows for client-server experiments.
- Both client and server must use matching connection settings.

## ▶️ How to Run the Experiments

### Step 1: Clone the Repository

```bash
git clone https://github.com/yagnasribitra-cell/CN-LAB-EXPERIMENTS.git
```

### Step 2: Open the Project Folder

```bash
cd CN-LAB-EXPERIMENTS
```

### Step 3: Run the Server

Open the first terminal and execute the required server program.

Example:

```bash
python DNS_server.py
```

### Step 4: Run the Client

Open a second terminal and execute:

```bash
python DNS_client.py
```

Similarly, run the TCP and UDP experiments using their respective client and server files:

**TCP:**
```bash
python TCP_server.py
python TCP_client.py
```

**UDP:**
```bash
python UDP_server.py
python UDP_client.py
```

**Note:** Start the server before running the client. Run each server and client in separate terminals. Make sure their IP address and port settings match.

## 📚 Learning Outcomes

Through these experiments, I gained knowledge of:

- Fundamentals of computer networks.
- Client-server architecture.
- Python socket programming.
- DNS and IP address resolution.
- TCP and UDP protocols.
- Sending and receiving data over a network.
- Practical implementation of networking concepts.

## 🚀 Future Enhancements

- Add more computer networking experiments.
- Implement additional networking protocols.
- Improve error handling.
- Include experiment outputs and screenshots.
- Explore advanced networking concepts.

## 👩‍💻 Author

**Yagnasri Bitra**

GitHub: [@yagnasribitra-cell](https://github.com/yagnasribitra-cell)

---

⭐ If you find this repository useful, feel free to explore and learn from these experiments.

**Domain:** Computer Networks  
**Language:** Python  
**Core Concepts:** DNS | TCP | UDP | Socket Programming | Client-Server Communication
