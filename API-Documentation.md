# API Documentation
Preliminary API docs for https://cape-app.herokuapp.com/

## Papers
Papers are created/retrieved in JSON format. Things marked as (TENTATIVE) _will_ change in the near future.  
Requests must include `Content-Type: application/json; Accept: application/json` in the header.

**Paper JSON Schema**

**UPDATED**

```json
{
    "_id": "58d014dc43755a31d0d870e2",
    "title": "New test paper 2",
    "owner": {
        "_id": "58b9c5315bbae90fec26115f",
        "fullName": "Ike Wang",
        "firstName": "Ike",
        "lastName": "Wang"
    },
    "url": "https://capefs.s3.amazonaws.com/1490031836047",
    "preferences": ["I am ok with direct edits", "I want proofreaders to use Track Changes"],
    "needs": ["I need help with grammar", "I need help with content"],
    "proofreaders": [{
        "user": {
            "_id": "58b9c5315bbae90fec26115f",
            "fullName": "Ike Wang",
            "firstName": "Ike",
            "lastName": "Wang"
        },
        "responded": true,
        "url": "https://capefs.s3.amazonaws.com/1490031581604"
    }]
}
```

Key | Value
--- | -----
_id | The unique id assigned to the paper.
title | The title of the paper.
owner | (TENTATIVE) The name of the paper's owner.
url | The url to the document file. Use for downloading/displaying the document.
preferences[] | (TENTATIVE) An array containing the preferences for proofreading.
proofreaders[] | (TENTATIVE) An array containing assigned proofreaders.
proofreaders[].name | (TENTATIVE) The name of the proofreader.
proofreaders[].responded | (TENTATIVE) A boolean specifying if they have uploaded a response.
proofreaders[].url | (TENTATIVE) The url of the uploaded document, if applicable.

---

### Get a list of papers
Retrieves a list of (currently, ALL) papers in the database. Returns a JSON object containing an array of papers.

> GET /api/papers

**Response**
```json
{
    "papers": [{
        "_id": "58b8aec99234103984e0f8d1",
        "title": "Paper 2",
        "owner": "Isaac",
        "url": "http://interoperability.blob.core.windows.net/files/MS-DOCX/[MS-DOCX]-160922.docx",
        "preferences": ["I only want comments", "I need help with grammar"],
        "proofreaders": [{
            "name": "Jaime",
            "responded": false,
			"url": null
        }]
    }, {
        "_id": "58b6edad7345700004a951a3",
        "title": "Paper 1",
        "owner": "Bob",
        "url": "http://interoperability.blob.core.windows.net/files/MS-DOCX/[MS-DOCX]-160922.docx",
        "preferences": ["I am ok with direct edits", "I want proofreaders to use Track Changes", "I need help with content", "I need help soon"],
        "proofreaders": []
    }]
}
```

---

### Get a specific paper
Retrieves a paper with the specified paperId (replace ":paperId" with a paper's "_id" value).

> GET /api/papers/:paperId

**Response**
```json
{
    "_id": "58b8aec99234103984e0f8d1",
    "title": "Paper 2",
    "owner": "Isaac",
    "url": "http://interoperability.blob.core.windows.net/files/MS-DOCX/[MS-DOCX]-160922.docx",
    "preferences": ["I only want comments", "I need help with grammar"],
    "proofreaders": [{
        "name": "Jaime",
        "responded": false,
        "url": null
    }]
}
```

---

### Create a paper
TBD

> POST /api/papers

---

### Modify a paper
TBD

> PATCH /api/papers/:paperId

---

### Delete a paper
Deletes a paper with the specified paperId.

> DELETE /api/papers/:paperId
