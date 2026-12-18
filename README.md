# terraform-azurerm-avm-lib-policies-alz

The QBY AVM Library supercedes the old [q.beyond Archetype Library](https://github.com/qbeyond/terraform-azurerm-archetype-lib)
that was based off the (now deprecated) [Cloud Adoption Framework](https://github.com/Azure/terraform-azurerm-caf-enterprise-scale).
It instead enriches the new [Azure Landing Zone Accelerator](https://azure.github.io/Azure-Landing-Zones/accelerator/) with useful
Azure policy definitions and assignments, provided by q.beyond.

## Policy's with Special Requirements

This Policy's require the implementation of the Microsoft built-in Policy's "Deploy-VM-Monitoring", "Deploy-VMSS-Monitoring", "Deploy-vmHybr-Monitoring"
- QBY - Associate Linux Syslog DCR 01
- QBY - Associate Linux Syslog DCR 02
- QBY - Associate Windows EventLogBasic DCR

## Usage

```
provider "alz" {
  library_references = [
    {
      custom_url = "github.com/qbeyond/terraform-azurerm-avm-lib-policies-alz//qby?ref=v1.0.0" # Custom policies by QBY
    },
    {
      custom_url = "github.com/qbeyond/terraform-azurerm-avm-lib-policies-alz//alz_extend?ref=v1.0.0" # Extends default Microsoft library
    }
  ]
}
```