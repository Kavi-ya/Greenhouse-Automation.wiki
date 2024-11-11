# 🌱 Greenhouse Automated System

Welcome to the Greenhouse Automated System project! This system is designed to automate and optimize the environmental conditions of a greenhouse using real-time sensor data and remote control functionalities.

## 🚀 Features

- **Real-Time Monitoring**  
  Monitor soil moisture, temperature, and humidity through Firebase integration.

- **Automated Control**  
  Automatically control fans and water pumps based on sensor readings to maintain optimal conditions.

- **Remote Management**  
  Manage and control the system remotely using a web-based interface built with React.

## 🛠️ Technologies Used

- **Hardware:**  
  - ESP32 microcontroller  
  - Soil moisture, temperature, and humidity sensors  
  - Water pump and fan

- **Software:**  
  - Arduino IDE for firmware development  
  - Firebase for real-time data storage and synchronization  
  - Next Js for the web-based dashboard  
  - Firebase_ESP_Client library for ESP32-Firebase communication

## 📁 Project Structure

```
Greenhouse_Automated_System/
├── src/                    # Source code for ESP32
├── web dashboard/          # React project for web interface
├── docs/                   # Documentation
├── hardware/               # Circuit diagrams and hardware setup
└── README.md               # Project overview
```

## 🚨 How to Use

### Prerequisites

- Arduino IDE with necessary ESP32 board configuration.
- Firebase project set up with the Firebase Realtime Database.
- React installed for the web interface.

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/Greenhouse_Automated_System.git
   ```
2. **Flash the ESP32:**
   - Open the `src` folder in Arduino IDE.
   - Configure Wi-Fi and Firebase credentials in the code.
   - Upload the code to the ESP32.

3. **Run the Web Dashboard:**
   ```bash
   cd web-dashboard
   npm install
   npm start
   ```

4. **Access the Dashboard:**  
   Open your browser and navigate to `http://localhost:3000`.

## 📖 Documentation

For detailed setup instructions and system documentation, please refer to the [Docs folder](./docs).

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](./CONTRIBUTING.md) to get started.

## 📞 Contact

For questions or suggestions, feel free to reach out:  
- **Email:** k.kavindusahan.s@gmail.com  
- **GitHub:** [your-username](https://github.com/Kavi-ya
![1 (1)](https://github.com/user-attachments/assets/aeab1cd1-6ac7-4c06-b094-91a9ff810ddc)
![1 (2)](https://github.com/user-attachments/assets/274c9a5d-9f8e-470b-a73f-6c9044640096)
)

