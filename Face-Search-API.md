# Face Search API Documentation

Documentation of [bool64.com](https://bool64.com) Face Search API Product

## General Requirements

- [ ] Bool64 Account ([Register Here](https://user.bool64.com/auth/register))
- [ ] Bool64 Token (Get it [here](https://user.bool64.com/tokens?page=token-list))
- [ ] Assigned Server (Get it [here](https://user.bool64.com/settings?page=subscriptions))
- [ ] All Request must contain **B64-Api-Key**

## Variables

Before begin the API Documentation, here's example of required "variable" that will be used for example

| Variable    | Example Value                              |
|-------------|--------------------------------------------|
| server_addr | https://fs-serv.bool64.com                 |
| token       | Q77BG0E02x5TRR4Bzgyl5.U4BDLbeKJep6Ga6iIK5e |

## Contents

- [Face Add](#face-add)
- [Face Find](#face-find)
- [Face Delete](#face-delete)
- [Important Notes](#important-notes)
- [Not So Important Notes](#not-so-important-notes)

## Face Add

- **Method**: POST
- **Content-Type**: multipart/form-data
- **Forms**: 
     - `file` (required) contain image of single face
     - `identity` your identity for the face
     - `raw_data` your additional data
- **Return**: JSON

#### Example

```bash
curl --request POST \
  --url https://fs-serv.bool64.com/api/v1/face/add \
  --header 'B64-Api-Key: Q77BG0E02x5TRR4Bzgyl5.U4BDLbeKJep6Ga6iIK5e' \
  --header 'Content-Type: multipart/form-data' \
  --form file=@/path/to/file.jpg \
  --form identity=4bc63f0e-7631-462d-b525-9e904a561e3a
```

## Face Find

- **Method**: POST
- **Content-Type**: multipart/form-data
- **Forms**: 
     - `file` (required) contain image of single face
- **Return**: JSON

#### Example

```bash
curl --request POST \
  --url https://fs-serv.bool64.com/api/v1/face/find \
  --header 'B64-Api-Key: Q77BG0E02x5TRR4Bzgyl5.U4BDLbeKJep6Ga6iIK5e' \
  --header 'Content-Type: multipart/form-data' \
  --form file=@/path/to/file.jpg
```

## Face Delete

- **Method**: GET
- **Content-Type**: multipart/form-data
- **Forms**: 
     - `file` (required) contain image of single face
- **Return**: JSON

#### Example

```bash
curl --request POST \
  --url https://fs-serv.bool64.com/api/v1/face/delete?face_id=4bc63f0e-7631-462d-b525-9e904a561e3a \
  --header 'B64-Api-Key: Q77BG0E02x5TRR4Bzgyl5.U4BDLbeKJep6Ga6iIK5e'
```

## Important Notes

- Max file size are 1MB
- Only jpg/jpeg are allowed
- HTTP Response Code follows standards rules

## Not So Important Notes

- Your can use [curl.trillworks.com](https://curl.trillworks.com/) for converting curl command to any language you want
