# How to Find the **COLLECTION_ALIAS** of a Dataverse Collection

The **COLLECTION_ALIAS** of a Dataverse collection is a unique identifier often visible in the URL when accessing a collection via the web interface.

Here’s how to locate it:

---

### **Case 1: URL with `?alias=`**
In URLs containing `?alias=`, the **COLLECTION_ALIAS** appears directly after the `alias=` parameter.

**Example:**  
For the University of Toronto Dataverse at  
`https://borealisdata.ca/dataverse.xhtml?alias=toronto`,  
the **COLLECTION_ALIAS** is:  `toronto`

<img src="https://github.com/user-attachments/assets/c56e2299-a95c-4cda-b614-3a89517768db" alt="Browser showing the University of Toronto Dataverse URL with the alias=toronto parameter highlighted." width="500">

---

### **Case 2: URL Ending with a Slash (`/`)**
For URLs that do not include `?alias=`, the **COLLECTION_ALIAS** might appear after the last `/` in the URL.

**Example:**  
For a Dataverse collection with a URL like  
`https://dataverse.example.edu/dataverse/collection_name`,  
the **COLLECTION_ALIAS** is:  `collection_name`

<img src="https://github.com/user-attachments/assets/71a3c455-2cff-49c7-b77d-0636d5afa599" alt="Browser showing the University of Toronto Dataverse URL with /toronto at the end of the path highlighted." width="500">

---

### Usage in the Tool

Once you have identified the **COLLECTION_ALIAS**, you can input it into the command.

In this example, the **COLLECTION_ALIAS** is `toronto`. To run the tool with the following options:
- Crawl the Representation & Data file dataset metadata (in JSON format) `[-d]`
- Output the Representation & Data file dataset metadata in CSV format `[-s]`
- Use the `latest` version of datasets in this collection `[-v VERSION]`

Use the command:

```bash
python3 dvmeta/main.py -c 'toronto' -v 'latest' -d -s
