Welcome to the KPMG-Tech-Challenge wiki!
 
Challenge #1

A 3-tier environment is a common setup. Use a tool of your choosing/familiarity create these resources on a cloud environment (Azure/AWS/GCP). Please remember we will not be judged on the outcome but more focusing on the approach, style and reproducibility.


Solution:

To create a 3-tier environment on a azure cloud platform, we typically need to follow these steps:

### Create resource group
resource "azurerm_resource_group" "rg" {
  name     = "my-resource-group"
  location = "eastus"
}

# Create virtual network
resource "azurerm_virtual_network" "vnet" {
  name                = "my-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

# Create subnet for web tier
resource "azurerm_subnet" "web" {
  name                 = "web-subnet"
  address_prefix       = "10.0.1.0/24"
  virtual_network_name = azurerm_virtual_network.vnet.name
  resource_group_name  = azurerm_resource_group.rg.name
}

# Create subnet for app tier
resource "azurerm_subnet" "app" {
  name                 = "app-subnet"
  address_prefix       = "10.0.2.0/24"
  virtual_network_name = azurerm_virtual_network.vnet.name
  resource_group_name  = azurerm_resource_group.rg.name
}

# Create subnet for database tier
resource "azurerm_subnet" "db" {
  name                 = "db-subnet"
  address_prefix       = "10.0.3.0/24"
  virtual_network_name = azurerm_virtual_network.vnet.name
  resource_group_name  = azurerm_resource_group.rg.name
}

# Create network security group for web tier
resource "azurerm_network_security_group" "web_nsg" {
  name                = "web-nsg"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  security_rule {
    name                       = "http"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "80"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

# Create network security group for app tier
resource "azurerm_network_security_group" "app_nsg" {
  name                = "app-nsg"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

# Create network security group for database tier
resource "azurerm_network_security_group" "db_nsg" {
  name                = "db-nsg"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

# Create public IP for web tier
resource "azurerm_public_ip" "web_ip" {
  name                = "web-ip"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method   = "Static"
}

# Create network interface for web tier
resource "azurerm_network_interface" "web_nic" {
  name                = "web-nic"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "web-ip-config"
    subnet_id                     = azurerm_subnet.web.id
    private_ip_address_allocation = "Dynamic
}
}


Challenge #2

We need to write code that will query the meta data of an instance within AWS or Azure or GCP and provide a json formatted output. 
The choice of language and implementation is up to you.


Solution: In Azure

from azure.identity import DefaultAzureCredential
from azure.mgmt.compute import ComputeManagementClient

credential = DefaultAzureCredential()

subscription_id = "<your-subscription-id>"
resource_group_name = "<your-resource-group-name>"

vm_name = "<your-vm-name>"

compute_client = ComputeManagementClient(credential, subscription_id)

instance_metadata = compute_client.virtual_machines.get(resource_group_name, vm_name).instance_view.instance_metadata

metadata_dict = {}

for item in instance_metadata:
    metadata_dict[item.name] = item.value


import json
metadata_json = json.dumps(metadata_dict)

print(metadata_json)

Challenge #3

We have a nested object. We would like a function where you pass in the object and a key and get back the value. 
The choice of language and implementation is up to you

Solution:

Python Function as below-

def get_value(nested_object, key):
    """
    Given a nested object and a key, returns the value for that key.
    If the key is not found, returns None.
    """
    # Split the key into a list of nested keys
    keys = key.split(".")
    
    # Loop through each key in the list
    for k in keys:
        # If the key is not found, return None
        if nested_object.get(k) is None:
            return None
        # If the key is found, update the nested object to the value associated with the key
        nested_object = nested_object[k]
    
    # Return the final value
    return nested_object

