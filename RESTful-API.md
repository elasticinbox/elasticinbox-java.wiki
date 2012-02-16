## Table of Contents

* [Accounts](#accounts)
* [Labels](#labels)
* [Messages](#messages)

## <a name="accounts"></a>Accounts

### Add account

Initializes new account. After initialization returns mailbox path.

```shell
curl -XPOST "http://localhost:8080/rest/v1/user@elasticinbox.com"
```

Response:

```shell
HTTP/1.1 201 Created
Location: http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox
```

### Get account information

This method was not implemented yet.

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com"
```

Response:

```shell
...
```

### Delete account

Deletes account and all data including messages (blob store and metadata).

```shell
curl -XDELETE "http://localhost:8080/rest/v1/user@elasticinbox.com"
```

Response:

```shell
HTTP/1.1 204 No Content
```

### Purge account

Purges all deleted messages in the account older than the given date.

Parameters:

* `age` - Delete messages older than given age. If not specified all messages in queue are purged. Date can be in any format in the current locale which is understood by the java.text.DateFormat.parse(String), for instance "2011/04/15" or "2011/05/01 14:30".

```shell
curl -XPUT "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/purge?age=2011%2F04%2F16"
```

Response:

```shell
HTTP/1.1 204 No Content
```

### Restore

Restore deleted messages. Not yet implemented.

## <a name="labels"></a>Labels

### Get all labels

Returns all labels and their IDs:

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox"
```

Response:

```javascript
{
    "0": "all",
    "1": "inbox",
    "2": "drafts",
    "3": "sent",
    "4": "trash",
    "5": "spam",
    "6": "starred",
    "7": "flagged",
    "8": "social",
    "9": "attachments",
    "123": "CustomLabel"
}
```

Optionally, if requested (set `metadata=true`), will return total and new message count and total message size for each of the labels:

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox?metadata=true"
```

Response:

```javascript
{
    "0": {
        "name": "all",
        "total": 51,
        "new": 13,
        "size": 13974
    },
    "1": {
        "name": "inbox",
        "total": 51,
        "new": 13,
        "size": 13974
    },
    "2": {
        "name": "drafts",
        "total": 0,
        "new": 0,
        "size": 0
    },
    ...
}
```

### Add new label

Each user can add custom labels (similar to conventional folders). Label IDs for new labels are generated automatically and unique within account. There can be maximum of 10.000 labels in each account. ElasticInbox will also check label name and error will be returned if label with the same name already exists.

_Note:_ Label name is case insensitive and always lowercased.

```shell
curl -XPOST "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/label?name=CustomLabel"
```

Response will return location for new label as well as javascript containing generated ID for the new label:

```shell
HTTP/1.1 201 Created
Location: http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/label/306

{"id":306}
```

* Error 400 (Bad Request) returned if label name disallowed (e.g. reserved).
* Error 409 (Conflict) returned if label with the given name already exists.

### Rename label

To rename label simply call following URL:

```shell
curl -XPUT "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/label/306?name=RenameMyLabel"
```

Response:

```shell
HTTP/1.1 204 No Content
```

* Error 400 (Bad Request) returned if new label name disallowed (e.g. reserved) or label id not found.
* Error 409 (Conflict) returned if label with the given name already exists.

### Delete label

This operation deletes label and removes label from all associated messages. Note that messages are not deleted and can always be accessed from ALL_MAILS label.

```shell
curl -XDELETE "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/label/306"
```

Response:

```shell
HTTP/1.1 204 No Content
```

## <a name="messages"></a>Messages

### List messages

Messages for the given label ID can be listed using the following call.

It's important to note that messages are always ordered by their Type1 UUID (time).

Parameters:

* `count` - This parameter to changes the number of returned messages. By default call will return only 50 messages.
* `start` - UUID of the first message to start listing from.
* `metadata` - If this parameter set to `true` then message headers will be included in result. By default only message IDs are returned.
* `reverse` - Defines order of messages. By default messages fetched in reverse order (true) in timeline (i.e. newest first). Set to `false` to list messages in ascending time order (i.e. oldest first).

Example 1:

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/label/1"
```

Result:

```javascript
[
   "e5595060-f81d-11df-bc91-080027267700",
   "e5590240-f81d-11df-a533-080027267700",
   "e5586600-f81d-11df-8cc2-080027267700",
   ...
]
```

Example 2:

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/label/1?metadata=true&count=2&start=e5586600-f81d-11df-8cc2-080027267700"
```

Result:

```javascript
{
    "e5572d80-f81d-11df-bc91-080027267700": {
        "labels": [0, 1],
        "size": 1477,
        "date": "2010-11-24T22:55:12.000+0000",
        "subject": "My message subject",
        "uri": "blob://fs-local/container/user@elasticinbox.com:753eef70-d5fb-14ce-abd4-040cced3bd7a",
        "markers": [
            "SEEN",
            "REPLIED"
        ],
        "from": [{
                "address": "test@elasticinbox.com",
                "name": "John Doe"
            }],
        "to": [{
                "address": "user@elasticinbox.com",
                "name": "ElasticInbox User"
            }],
        "cc": [{
                "address": "another@elasticinbox.com",
                "name": "Another User"
            }]
    },
    "10b88ed0-f5c4-11df-8691-080027267700": {
        "labels": [0, 1, 3],
        "size": 149490,
        "date": "2010-11-21T23:07:08.000+0000",
        "subject": "FW: Attachments",
        "from": [{
                "address": "rustam@elasticinbox.com",
                "name": "Rustam Aliyev"
            }],
        "to": [{
                "address": "user@elasticinbox.com",
                "name": ""
            }],
        "parts": {
            "3": {
                "size": 64736,
                "fileName": "elasticinbox.png",
                "mimeType": "image/png"
            },
            "2": {
                "size": 27136,
                "fileName": "Letter.doc",
                "mimeType": "application/msword"
            }
        }
    }
}
```

### Get parsed message

The following call will retrieve all message headers and body parsed into javascript structure. Message body will be returned in `textBody` and `htmlBody` for relevant mime types.

Parameters:

* `adjacent` - Will fetch previous and next messages by date in the given label. This parameter requires `label` parameter. Note that it will not check if message actually belongs to the given label.
* `label` - Requred by `adjacent` parameter for fetching previous and next IDs.
* `markseen` - Often immediately after reading message it has to be marked as SEEN. You can achieve it by setting this option to `true`.

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e54f6550-f81d-11df-a9d1-080027267700?adjacent=true&label=1"
```

```javascript
{
    "message": {
        "labels": [0, 1],
        "size": 1123,
        "date": "2010-11-24T22:55:12.000+0000",
        "subject": "UTF8 başlıqlarını test edilməsi üçün mövzu",
        "uri": "blob://fs-local/container/user@elasticinbox.com:753eef70-d5fb-14ce-abd4-040cced3bd7a",
        "from": [{
                "address": "test@elasticinbox.com",
                "name": "John Doe" }],
        "to": [{
                "address": "user@elasticinbox.com",
                "name": "ElasticInbox User" }],
        "htmlBody": "This is sample <u>html</u> message body.<br><br>-- EI<br>"
    },
    "prev": "e550ebf0-f81d-11df-bc91-080027267700",
    "next": "e54d4270-f81d-11df-8cc2-080027267700"
}
```

### Get original message

Fetches original message source:

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e54f6550-f81d-11df-a9d1-080027267700/raw"
```

Returns original message source as `text/plain` in chunks (length not defined in headers):

```
HTTP/1.1 200 OK
Content-Type: text/plain
Transfer-Encoding: chunked

Received: from mx02 (mx02 [127.0.0.1])
        by mx.google.com with ESMTP id tn5si19562066bkb.45.2011.12.05.09.53.49;
        Mon, 05 Dec 2011 09:53:50 -0800 (PST)
Received: by mx02 (Postfix, from userid 48)
	id AB80628CA95; Mon,  5 Dec 2011 21:53:48 +0400 (AZT)
Date: Mon, 5 Dec 2011 21:53:48 +0400
To: =?utf-8?B?w4dhdGTEsXLEsWxtYWzEsSDDnG52YW4=?= <test@elasticinbox.com>
From: =?utf-8?B?UsO8c3TJmW0gxo9saXlldg==?= <rustam@elasticinbox.com>
Subject: =?utf-8?B?VVRGOCBUZXN0IMO8w6fDvG4gbcO2dnp1IGZpa2lsyZnFn23JmW1pxZ/JmW0=?=
Message-ID: <3917ea5a412bc64e0c1f04d81ac2e5c6@elasticinbox.com>
MIME-Version: 1.0
Content-Type: multipart/alternative;
	boundary="b1_3917ea5a412bc64e0c1f04d81ac2e5c6"
...
```

### Get original message URI

Using this method you can fetch URI of the original message. This is useful if you don't want ElasticInbox to act as a proxy and fetch message contents from the object store.

```shell
curl -v -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e54f6550-f81d-11df-a9d1-080027267700/url"
```

Result:

```shell
HTTP/1.1 307 Temporary Redirect
Location: blob://fs-local/container/user@elasticinbox.com:753eef70-d5fb-14ce-abd4-040cced3bd7a
```

### Get message part by Part ID

This method allows fetching mime part by it's part number.

Each mime part (header, body, attachment) identified by their part number. The part number is a string of integers delimited by period which index into a body part list as per the IMAP4 specification (e.g. "2" or "3.1").

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e54f6550-f81d-11df-a9d1-080027267700/3.1"
```

Returns binary content of part "3.1" with relevant MIME type.

### Get message part by Content ID

MIME parts can also be fetched by Content-ID which is usually used for inline attachments. Content-ID string in request MUST be enclosed within angle brackets (similar to RFC2392).

```shell
curl -XGET "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e54f6550-f81d-11df-a9d1-080027267700/<inline-image>"
```

Returns binary content with relevant MIME type.

### Store message

To upload and store message following method can be used. If no label specified message will be stored only in ALL (0) label.

Parameters:

* `label` - These labels will be automatically applied to the message. Specify multiple times to apply multiple labels.
* `marker` - These markers will be automatically applied to the message. Specify multiple times to apply multiple markers.

```shell
curl -XPOST "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message?label=3&label=100&marker=seen" \
     -T elasticinbox/test/01-headers-utf8.eml
```

Returns URL for new message as well as javascript with message id:

```shell
HTTP/1.1 201 Created
Location: http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e5031a10-f81d-11df-a88e-080027267700

{"id":"e5031a10-f81d-11df-a88e-080027267700"}
```

### Update message

This operation is similar to the "store message" but it is handy for updating already existing message. Update process is performed in following steps:

* Store new message with new messageId but preserving existing labels and markers.
* Then delete updated message.

As a result all information other than labels and markers will be replaced with the new content (and removed if does not exist in the new version).

```shell
curl -XPOST "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/95cc4160-b131-11e0-a275-080027a49b23" \
     -T elasticinbox/test/02-headers-anothermessage.eml
```

Returns URL for updated message as well as javascript with the new message id:

```shell
HTTP/1.1 201 Created
Location: http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/9c0063e0-b131-11e0-a275-080027a49b23

{"id":"9c0063e0-b131-11e0-a275-080027a49b23"}
```

### Modify message (labels and markers)

This method allows adding and removing of labels and markers.

Parameters:

* `addlabel` - add new label to message
* `removelabel` - remove label from message
* `addmarker` - add marker to message
* `removemarker` - remove marker from message

Each of the parameters can be used multiple times in order to add/remove multiple labels/markers.

```shell
curl -XPUT "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e5031a10-f81d-11df-a88e-080027267700?addlabel=3&addlabel=540&removemarker=seen"
```

Response:

```shell
HTTP/1.1 204 No Content
```

### Delete message

Note that this operation only removes messages from all indexes (including ALL_MAILS) and adds to the special PURGE index. Message will still be accessible directly by ID after this operation. To completely delete message from metadata and blob store you need to issue purge command after delete.

To delete message:

```shell
curl -XDELETE "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message/e5031a10-f81d-11df-a88e-080027267700"
```

Result:

```shell
HTTP/1.1 204 No Content
```

If message does not exist HTTP Error 400 (Bad Request) will be returned.

### Modify multiple messages

Often it's required to perform same operation for multiple messages. This method supports multiple message modification (labels and markers) within single request.

Parameters:

* `addlabel` - add new label to message
* `removelabel` - remove label from message
* `addmarker` - add marker to message
* `removemarker` - remove marker from message

Each of the parameters can be used multiple times in order to add/remove multiple labels/markers.

Request should include javascript array of message UUIDs:

```shell
curl -XPUT "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message?addlabel=3&addlabel=540&removemarker=seen" \
     -d "[\"e5031a10-f81d-11df-a88e-080027267700\", \"e54f6550-f81d-11df-a9d1-080027267700\"]" \
     -H "Content-Type: application/javascript"
```

Response:

```shell
HTTP/1.1 204 No Content
```

### Delete multiple messages

This method supports multiple message deletion with single request. Request should include javascript array of message UUIDs:

```shell
curl -XDELETE "http://localhost:8080/rest/v1/user@elasticinbox.com/mailbox/message" \
     -d "[\"e5031a10-f81d-11df-a88e-080027267700\", \"e54f6550-f81d-11df-a9d1-080027267700\"]" \
     -H "Content-Type: application/javascript"
```

Response:

```shell
HTTP/1.1 204 No Content
```
