# Azure Policy Lab - Cloud Governance Implementation

## Lab Summary

This lab demonstrates the implementation of Azure Policy for enforcing organizational compliance and security standards at MapleTech Solutions. The objective was to establish governance guardrails that restrict resource deployment to approved regions, enforce mandatory tagging, and prevent creation of public IP addresses.

## Video Demo

🎥 **[Lab Demonstration Video](https://youtu.be/AZ3U9O-jzcs)**  

## Policy Implementations

### Policy 1: Region Restriction (`Only-CanadaCentral`)
**Purpose**: Ensures all resources are deployed only in the Canada Central region  
**Effect**: Deny  
**Business Justification**: 
- Data sovereignty compliance
- Cost optimization through regional consolidation
- Reduced latency for Canadian users

**Key Implementation Details**:
- Allows both `canadacentral` and `global` locations
- Applies to all resource types
- Immediate enforcement upon assignment

### Policy 2: Mandatory Tagging (`Require-ProjectName-Tag`)
**Purpose**: Requires all resources to include a `ProjectName` tag  
**Effect**: Deny  
**Business Justification**:
- Cost allocation and tracking
- Resource ownership identification
- Automated resource management

**Key Implementation Details**:
- Excludes resource groups from tagging requirement
- Checks for both tag existence and non-empty values
- Case-sensitive tag name matching

### Policy 3: Public IP Restriction (`Deny-Public-IP`)
**Purpose**: Prevents creation of public IP addresses  
**Effect**: Deny  
**Business Justification**:
- Reduces attack surface
- Enforces private networking architecture
- Prevents accidental exposure of resources

**Key Implementation Details**:
- Targets `Microsoft.Network/publicIPAddresses` resource type
- Complete blocking of public IP creation
- Forces use of private endpoints and VPN connectivity

## Policy Initiative: MapleTech Secure Foundation

The three policies are grouped into a comprehensive initiative that provides:
- **Centralized management** of related compliance rules
- **Simplified assignment** process for administrators
- **Consistent enforcement** across the organization
- **Unified reporting** on compliance status

## Test Results

| Test Case | Resource Type | Location | Tags | Expected Result | Actual Result | ✅/❌ |
|-----------|--------------|----------|------|-----------------|---------------|-------|
| VM in East US | Virtual Machine | East US | ProjectName=Test | Denied (Region) | Denied | ✅ |
| Storage without tag | Storage Account | Canada Central | None | Denied (Tag) | Denied | ✅ |
| Public IP creation | Public IP | Canada Central | ProjectName=Test | Denied (Public IP) | Denied | ✅ |
| Compliant VM | Virtual Machine | Canada Central | ProjectName=Demo | Allowed | Allowed | ✅ |

## Challenges and Lessons Learned

### Challenges Encountered:
1. **Policy Propagation Delay**: Initial assignments took 10-15 minutes to become effective
2. **Tag Case Sensitivity**: Had to ensure exact case matching for `ProjectName`
3. **Resource Group Exclusion**: Needed to exclude resource groups from tagging policy
4. **Global Resources**: Had to account for global resources in region restriction policy

### Key Takeaways:
1. **Start Small**: Begin with a single resource group for testing before org-wide deployment
2. **Monitor Compliance**: Regular review of compliance dashboard is essential
3. **Developer Communication**: Clear communication about policy changes prevents deployment delays
4. **Exception Handling**: Plan for legitimate exceptions and approval processes
5. **Testing is Critical**: Thorough testing prevents blocking legitimate business activities

### Best Practices Identified:
- Use descriptive policy names and documentation
- Test policies in non-production environments first
- Implement monitoring and alerting for policy violations
- Establish clear escalation procedures for policy exceptions
- Regular review and update of policy definitions

## Future Enhancements

### Planned Improvements:
1. **Cost Management Policies**: Implement VM size restrictions and auto-shutdown rules
2. **Security Hardening**: Add policies for encryption requirements and network security groups
3. **Naming Conventions**: Enforce standardized resource naming patterns
4. **Automation Integration**: Connect with Azure DevOps for CI/CD compliance checks

### Scaling Considerations:
- Evaluate performance impact on large-scale deployments
- Develop policy exception request workflow
- Create role-based assignments for different teams
- Implement compliance reporting automation

## Files Structure

```
/policy-lab/
├── README.md (this file)
├── policy-definitions/
│   ├── Only-CanadaCentral.json
│   ├── Require-ProjectName-Tag.json
│   ├── Deny-Public-IP.json
│   └── MapleTech-Secure-Foundation.json
├── screenshots/
│   ├── policy-definitions-portal.png
│   ├── initiative-assignment.png
│   ├── test-case-failures.png
│   ├── test-case-success.png
│   └── compliance-dashboard.png
└── video-demo-link.md
```

## Technical Specifications

- **Azure Subscription**: [Your subscription name/ID]
- **Resource Group**: [Your test resource group name]
- **Policy Assignment Scope**: Resource Group level
- **Enforcement Mode**: Enabled (Deny)
- **Compliance Evaluation**: Real-time with 15-minute propagation

## Conclusion

This lab successfully demonstrated how Azure Policy can be leveraged to implement robust cloud governance at scale. The three-policy approach provides a strong foundation for organizational compliance while maintaining developer productivity. The initiative-based grouping simplifies management and ensures consistent enforcement across the organization.

The hands-on testing validated that policies work as designed, blocking non-compliant deployments while allowing legitimate resources that meet all requirements. This foundation can be extended with additional policies as organizational needs evolve.

---

**Course**: CST8919 – DevOps Security and Compliance  
**Student**: [Your Name]  
**Date**: [Submission Date]  
**Lab**: Azure Policy Implementation