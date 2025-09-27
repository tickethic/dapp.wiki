# Architecture of the Tickethic solution
## Bounded contexts
The Tickethic solution is divided into four main bounded contexts:
1. **Smart Contracts (EVM)**: This context handles all blockchain-related functionalities, including the creation and management of NFTs for artists, events, and tickets. It also manages event organizers and ticket sales.
2. **Accounting**: This context is responsible for tracking financial transactions, revenue sharing, and ensuring transparent distribution of funds between artists and event organizers.
3. **Others**: This context includes any additional services or functionalities that support the main operations of the Tickethic platform, such as gamifications, notifications, and analytics.

![Bounded contexts architecture](./images/diagrams/Architectures%20diagrams-Bounded%20contexts.svg)

## Contract Architecture
The smart contract architecture of Tickethic is designed to ensure modularity, security, and ease of maintenance. The main contracts include:
- **Event.sol**: The primary contract that manages event creation, ticket sales, payment distribution, and the verification system.
- **Artist.sol**: An ERC721 contract that represents artists with associated metadata.
- **Ticket.sol**: An ERC721 contract for event tickets, allowing for unique ticket identification and transferability.
- **Organizator.sol**: A contract that manages authorized event organizers, ensuring only verified entities can create and manage events.

## Deployment Architecture
The deployment architecture of Tickethic is designed to ensure scalability, security, and ease of use. The main components include:
- **Frontend (DApp)**: A Next.js application that serves as the user interface for artists, event organizers, and attendees. It interacts with the smart contracts on the blockchain.
- **Back for front (BFF)**: This service handle off-chain operations, such as user authentication, data storage, and integration with third-party services.
- **Blockchain Network**: The smart contracts are deployed on a compatible EVM blockchain, such as Polygon Amoy testnet, to leverage its scalability and low transaction costs.
  ![Architecture](./images/diagrams/Architectures%20diagrams-Architecture.svg)

### Evolutions
The architecture is subject to change as the project evolves. Future enhancements may include:
- **Microservices**: Breaking down the BFF into smaller, independent services for better scalability and maintainability.
- **Enhanced Security**: Implementing additional security measures, such as multi-signature wallets and advanced access controls.
- **User Experience Improvements**: Continuously enhancing the frontend for better usability and accessibility.


## Pipelines
The deployment and development pipelines are designed to ensure smooth integration, testing, and deployment of the Tickethic platform. The main pipelines include:
- **CI/CD Pipeline**: Automated processes for building, testing, and deploying the application. This includes:
  - **Smart Contract Testing**: Using Hardhat and Foundry to run comprehensive tests on the smart contracts.
  - **Frontend Testing**: Using Jest and React Testing Library to ensure the frontend is functioning correctly.
  - **Deployment**: Automated deployment scripts using Hardhat Ignition for smart contracts and FTP scripts for the frontend.
- **Monitoring and Logging**: Implementing monitoring tools to track the performance and health of the application, as well as logging mechanisms to capture important events and errors.
- **Feedback Loop**: Establishing a feedback loop with users to gather insights and continuously improve the platform based on user needs and experiences.

_diagrams to be added_