# System Architecture

## Database

### Topology

Due to the data model of firestore, we are nesting accounts in the main collection, and every account has a nested subcollection representing the items and tags.
