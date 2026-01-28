operational_procedures:
  monitoring:
    daily_checks:
      - Verify all medical devices connected
      - Check anomaly detection system status
      - Review QoS performance metrics
      - Validate backup systems
    
    weekly_checks:
      - Review security event logs
      - Update device inventory
      - Test failover procedures
      - Validate backup restoration

  maintenance_windows:
    standard: "Sunday 01:00-03:00"
    emergency: "Anytime with medical approval"
    blackout_periods:
      - "ICU shift change (06:00-07:00)"
      - "Morning rounds (08:00-10:00)"
      - "Evening rounds (18:00-20:00)"

  incident_response:
    medical_device_offline:
      step_1: "Verify physical connectivity"
      step_2: "Check PVLAN configuration"
      step_3: "Test from promiscuous port"
      step_4: "Emergency bypass procedure"
    
    network_anomaly_detected:
      step_1: "Validate alert severity"
      step_2: "Isolate affected segment"
      step_3: "Notify security team"
      step_4: "Preserve forensic data"

  change_management:
    standard_changes: "Pre-approved, documented"
    normal_changes: "48 hour notice required"
    emergency_changes: "Medical director approval"
    documentation_required: "All changes"

  training_requirements:
    network_team:
      - PVLAN configuration and troubleshooting
      - Medical device communication protocols
      - QoS policy management
    
    medical_staff:
      - Basic network outage reporting
      - Emergency communication procedures
      - Device connectivity verification