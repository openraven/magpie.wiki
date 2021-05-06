#  GCP Client dependencies
https://cloud.google.com/java/docs/setup

#  Authentication methods
If no credentails are specified in code. GCP will look for credentials in environment varialbes such as GOOGLE_APPLICATION_CREDENTIALS

# Top services to support
Google provides featured services list. It seems like a good idea to support them out of the box. Those are:
- Compute Engine
- Cloud Storage
- Cloud SDK
- Cloud SQL
- Google Kubernates Engine
- BigQuerry
- Cloud CDN
- Dataflow
- Operations
- Cloud Run
- Anthos
- Cloud Functions

# Persistence
For persistance the logical solution is to create class similar to AWSResource flow, but with more general member and class names to fit GCP and other cloud services in future
