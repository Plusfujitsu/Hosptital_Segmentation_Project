project:
  name: "Hospital Medical Device Segmentation"
  code_name: "Project Florence"
  start_date: "2026-01-27"
  target_completion: "2026-03-15"
  status: "Planning Phase"

author:
  name: "Manuel Alejandro Santana"
  role: "Network Security Architect"
  department: "Hospital IT Infrastructure"

objective: |
  Segment critical medical devices from administrative systems
  following ransomware incident in ICU. Implement zero-trust
  architecture for medical devices while maintaining 24/7
  operational availability.

scope:
  included:
    - ICU network infrastructure
    - All medical devices (ventilators, monitors, pumps)
    - Telemedicine systems
    - Network security systems
  
  excluded:
    - Biomedical device firmware updates
    - Hospital wireless network
    - Guest network systems

success_metrics:
  - Zero network interruptions during implementation
  - All medical devices properly inventoried and classified
  - Jitter <100ms for telemedicine traffic
  - Anomaly detection false positive rate <1%
  - RPO/RTO objectives met for critical systems

stakeholders:
  - ICU Medical Director
  - Chief Information Officer
  - Network Operations Team
  - Biomedical Engineering
  - Security Operations Center

risks:
  - Device discovery impacting network performance
  - PVLAN misconfiguration causing device isolation
  - QoS implementation affecting non-medical traffic
  - False positives from anomaly detection