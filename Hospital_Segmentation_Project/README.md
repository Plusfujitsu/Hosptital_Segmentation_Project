# Hospital Medical Device Segmentation Project - README.md

PROJECT OVERVIEW
This project implements network segmentation for critical medical devices
in response to a ransomware incident affecting the ICU. The solution provides
automated device inventory, micro-segmentation using Private VLANs, guaranteed
QoS for telemedicine, and AI-driven anomaly detection.

AUTHOR
Manuel Alejandro Santana
Network Security Architect
Project Date: January 27, 2026

PROJECT STRUCTURE
Google Drive/Hospital_Segmentation_Project/
├── diagrams/              # Network topology and workflows
│   └── network_topology.dot
├── configs/              # Configuration templates
│   ├── inventory_config.yaml
│   ├── segmentation_config.yaml
│   ├── qos_config.yaml
│   └── anomaly_detection_config.yaml
└── documentation/        # Project documentation
    ├── project_overview.md
    ├── deployment_plan.md
    └── operational_procedures.md

KEY FEATURES
1. Automated Device Inventory - CDP/LLDP + NetFlow discovery
2. Micro-segmentation - Private VLANs for medical device isolation
3. QoS Guarantees - <100ms jitter for telemedicine
4. Anomaly Detection - Machine learning-based traffic analysis

IMPLEMENTATION TIMELINE
- Phase 1: Discovery & Inventory (7 days)
- Phase 2: Design & Planning (5 days)
- Phase 3: Testing (3 days)
- Phase 4: Production Deployment (4 change windows)

SUCCESS CRITERIA
- Zero patient care disruption during implementation
- Complete inventory of all medical devices
- Successful isolation of medical devices using PVLANs
- Telemedicine traffic meeting QoS targets
- Operational anomaly detection system

EMERGENCY CONTACTS
- Network Operations: [Redacted]
- ICU Medical Director: [Redacted]
- Security Operations: [Redacted]

NOTES
- All changes must follow hospital change management procedures
- Medical director approval required for emergency changes
- 24/7 support available for critical issues
- This project addresses ICU ransomware incident security gaps
- Solution maintains 24/7 operational availability during implementation

PROJECT STATUS: Finalized
LAST UPDATED: 2026-01-27