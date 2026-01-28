deployment_plan:
  phase:
    - number: 1
      name: "Discovery & Inventory"
      duration: "7 days"
      tasks:
        - Enable CDP/LLDP on all switches
        - Configure NetFlow exporters
        - Deploy inventory collector
        - Validate device discovery
      rollback: "Disable discovery protocols"
    
    - number: 2
      name: "Design & Planning"
      duration: "5 days"
      tasks:
        - Analyze device traffic patterns
        - Design PVLAN structure
        - Create QoS policy maps
        - Develop change window schedule
      dependencies: [phase_1]
    
    - number: 3
      name: "Non-Disruptive Testing"
      duration: "3 days"
      tasks:
        - Test in lab environment
        - Validate PVLAN isolation
        - Test QoS policies
        - Train operations team
      testing_window: "02:00-04:00"
    
    - number: 4
      name: "Production Implementation"
      duration: "4 change windows"
      change_windows:
        - window_1:
          date: "2026-02-20"
          time: "01:00-03:00"
          activities:
            - Configure core switch PVLANs
            - Implement basic QoS
          backout_time: "02:30"
        
        - window_2:
          date: "2026-02-27"
          time: "01:00-03:00"
          activities:
            - Configure access switch PVLANs
            - Move medical devices
          verification:
            - Device connectivity test
            - Alarm system verification

  communication_plan:
    pre_change: "48 hours notification"
    during_change: "15 minute updates"
    post_change: "Implementation report"

  emergency_procedures:
    critical_issue_response:
      - Activate incident commander
      - Execute rollback plan
      - Notify medical staff
    contact_escalation:
      primary: "Network Team Lead"
      secondary: "IT Director"
      emergency: "ICU Charge Nurse"