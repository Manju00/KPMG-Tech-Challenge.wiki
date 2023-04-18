Welcome to the KPMG-Tech-Challenge wiki!
 
Challenge #1

A 3-tier environment is a common setup. Use a tool of your choosing/familiarity create these resources on a cloud environment (Azure/AWS/GCP). Please remember we will not be judged on the outcome but more focusing on the approach, style and reproducibility.


Solution:

To create a 3-tier environment on a cloud platform, we typically need to follow these steps:

1) Create a Azure Virtual Network and subnets: This is the foundation of the network infrastructure in the cloud. We need to create a Vnet that will house all our resources and then create subnets to host each tier of our environment.

2) Set up the web tier: The web tier is where users interact with the application. We can create a load balancer, virtual machine instances, and any other resources required to run our web application in this tier. We can use Azure Load Balancer to distribute traffic across multiple instances.

3) Set up the application tier: The application tier is where the business logic of our application resides. We can create virtual machine instances, containers, or serverless functions to run our application code. We can use Azure App Service to deploy and manage our application.

4) Set up the database tier: The database tier is where we store and retrieve data for our application. We can create a database server, configure security settings, and set up any necessary backups or failover mechanisms. We can use AWS RDS, Azure SQL Database, or GCP Cloud SQL to manage our databases.

5) Configure security and networking: We need to ensure that each tier of our environment is securely isolated and can communicate with the other tiers as needed. We can use tools like Azure Network Security Groups to set up network security.

Overall, the approach to creating a 3-tier environment on a cloud platform involves setting up a Vnet and subnets, creating resources for each tier, configuring security and networking, and ensuring that everything is working as expected. The exact steps and tools used may vary depending on the cloud platform being used, but the general principles remain the same.


Challenge #2

We need to write code that will query the meta data of an instance within AWS or Azure or GCP and provide a json formatted output. 
The choice of language and implementation is up to you.


Solution:

Here's an example code snippet in Python:

from azure.identity import DefaultAzureCredential
from azure.mgmt.compute import ComputeManagementClient

# Create a credential object using the default credentials in the environment
credential = DefaultAzureCredential()

# Specify the subscription ID and resource group name of the instance
subscription_id = "<your-subscription-id>"
resource_group_name = "<your-resource-group-name>"

# Specify the name of the instance
vm_name = "<your-vm-name>"

# Create a ComputeManagementClient object
compute_client = ComputeManagementClient(credential, subscription_id)

# Get the instance metadata by sending a GET request to the instance metadata service
instance_metadata = compute_client.virtual_machines.get(resource_group_name, vm_name).instance_view.instance_metadata

# Create a dictionary object to hold the instance metadata
metadata_dict = {}

# Loop through each metadata item and add it to the dictionary
for item in instance_metadata:
    metadata_dict[item.name] = item.value

# Convert the dictionary to JSON format
import json
metadata_json = json.dumps(metadata_dict)

# Print the JSON-formatted metadata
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

