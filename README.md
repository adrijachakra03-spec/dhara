
# DHARA
### National Land Acquisition Intelligence

DHARA is a collaborative hackathon project proposing a digital platform to organise and monitor the land acquisition lifecycle.

The platform models how land acquisition proposals can move between companies, district authorities, field officers, state and central authorities, and affected citizens — bringing different stages of the process into one structured interface.

## Overview

Land acquisition involves multiple stakeholders, administrative reviews, field verification, compensation decisions and implementation milestones.

DHARA explores how a unified digital workflow could improve visibility into these stages and make project progress easier to monitor.

## Key Features

### 1. Multi-Role Portals
Dedicated interfaces for different stakeholders:

- **Company Portal:** Submit project proposals and track project progress.
- **District Authority Portal:** Review proposals and field verification.
- **Field Officer Portal:** Access projects requiring field verification.
- **State Authority Portal:** Review projects at the state level.
- **Central Authority Portal:** Monitor projects at the national level.
- **SLCO Portal:** Manage compensation approval and payment records.
- **Citizen Portal:** View project and compensation status and acknowledge receipt.

### 2. Project Lifecycle Management

The application models a structured workflow covering:

1. Project proposal submission
2. Administrative review
3. Field verification
4. State and central oversight
5. Compensation approval
6. Compensation payment
7. Citizen acknowledgement
8. Project implementation and completion

### 3. Project Tracking

- View submitted project records.
- Monitor administrative stages.
- Track compensation and implementation status.
- Display project information such as location, land area and parcels.

### 4. Additional Modules

- GIS-oriented mapping components
- Blockchain ledger interface prototype
- Compensation monitoring
- Implementation and project completion dashboards
- PDF generation using jsPDF

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Routing | React Router |
| Mapping | Leaflet, React Leaflet |
| Charts | Recharts |
| Animations | Framer Motion |
| PDF Generation | jsPDF |
| Icons | Lucide React |

## Getting Started

### Prerequisites
- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/adrijachakra03-spec/dhara.git
```

Navigate to the project directory:

```bash
cd dhara
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## Project Status

DHARA is a hackathon-developed prototype.

The current implementation demonstrates the proposed user interfaces and workflow using browser-side sample and local storage data. It is not a production government system, and its blockchain ledger interface does not imply a live blockchain integration.

## Team & Contributions

Developed collaboratively as part of a hackathon.

### Contributors
- Adrija Chakraborty — [GitHub](https://github.com/adrijachakra03-spec)
- [Add other team members and their GitHub profiles]

### Individual Contributions
[Describe your specific modules, features and technical responsibilities here.]

## Future Scope

- Backend API and database integration
- Secure authentication and role-based access control
- Live GIS and land parcel data integration
- Integration with verified government data sources
- Production-ready audit trails and workflow management

---

**Repository:** [github.com/adrijachakra03-spec/dhara](https://github.com/adrijachakra03-spec/dhara)
