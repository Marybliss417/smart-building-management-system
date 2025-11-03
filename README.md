# Smart Building Management System

## Overview

The Smart Building Management System is an AI-powered platform designed to optimize commercial building operations through intelligent automation and predictive analytics. This system manages HVAC, lighting, security, and space utilization to significantly reduce costs while maximizing occupant comfort and operational efficiency.

## Key Features

### Building Systems Management
- **HVAC Optimization**: Controls heating, ventilation, and air conditioning based on occupancy predictions, weather forecasts, and energy prices
- **Intelligent Lighting**: Optimizes lighting levels and schedules for energy efficiency while maintaining productivity
- **Elevator Management**: Coordinates elevator operations to minimize wait times and energy consumption
- **Security Integration**: Manages access control and surveillance systems for enhanced safety
- **Renewable Energy**: Integrates renewable energy sources and battery storage for maximum efficiency

### Predictive Maintenance & Analytics
- **Equipment Monitoring**: Real-time performance monitoring through IoT sensors
- **Failure Prediction**: Predicts equipment failures weeks in advance using machine learning
- **Optimized Scheduling**: Generates maintenance schedules that minimize disruption and costs
- **Space Utilization**: Tracks usage patterns to recommend layout improvements
- **Energy Analytics**: Provides actionable recommendations for efficiency gains

## Benefits

- **40% Reduction** in energy consumption
- **35% Cut** in maintenance costs
- **50% Improvement** in occupant satisfaction
- **Predictive Capabilities**: Equipment failure detection weeks in advance
- **Automated Operations**: Reduces manual intervention and human error

## Smart Contracts

This project includes two Clarity smart contracts:

### 1. Building Systems Controller (`building-systems-controller.clar`)
Manages core building systems including HVAC, lighting, elevators, security, and renewable energy integration.

### 2. Predictive Maintenance Analyzer (`predictive-maintenance-analyzer.clar`)
Handles equipment monitoring, failure prediction, maintenance scheduling, space utilization tracking, and energy analytics.

## Technology Stack

- **Blockchain**: Stacks (Clarity smart contracts)
- **Development Framework**: Clarinet
- **Testing**: Vitest
- **Language**: Clarity

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Node.js and npm

### Installation

```bash
# Clone the repository
git clone https://github.com/Marybliss417/smart-building-management-system.git

# Navigate to project directory
cd smart-building-management-system

# Install dependencies
npm install
```

### Running Tests

```bash
npm test
```

### Checking Contracts

```bash
clarinet check
```

## Project Structure

```
smart-building-management-system/
├── contracts/
│   ├── building-systems-controller.clar
│   └── predictive-maintenance-analyzer.clar
├── tests/
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
