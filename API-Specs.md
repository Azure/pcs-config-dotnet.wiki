# Get solution settings

`GET /v1/solution/settings`

**Response**

Returns 200 OK and the solution setting object

The default setting object is:
```
{
  "Name": "My Solution"
  "Description": "My Solution Description"
}
```

# Set solution settings

`PUT /v1/solution/settings`

The request body could be any JSON object

**Response**

Returns 200 OK and the new solution setting object

# Get the solution logo

`GET /v1/solution/logos/{slotName}`

The slotName could be any string. For example, front-end could use "formal" for formal log, and  "preview" for preview logo.

**Response**

Returns 200 OK and the image binary, with header `content-type`

If no customer logo uploaded to given slot, it returns the default logo

# Upload the solution logo

`PUT /v1/solution/logos/{slotName}`

The request body should be the image binary. Service will save the image and header `content-type` to storage, and return them for later GET request.

**Response**

Returns 200 OK and the upload logo image, with header "content-type"

# Get device group list

`GET /v1/devicegrouplist`

**Response**

Returns 200 OK and the group list object:
```
[
  {
    "id": ...
    "displayName": ...
  },
  ...
]
```

# Get single device group definition

`GET /v1/devicegroups/{groupId}`

**Response**

Returns 200 OK and the definition object
```
{
  "displayName": ...
  "clauses": [
    {
      "key": ...
      "operator": ...
      "value": ...
    },
    ...
  ],
  "etag": ...
}
```

The `operator` field could be one of strings below: `EQ`, `NE`, `LT`, `GT`, `LE`, `GE`, `IN`

The `value` field could be any primitive type: `string`, `number`, `Boolean`, or array of primitive type (only for operator `IN`)

If the given group ID does not exist, it returns 404 NotFound

# Upsert single device group definition

`PUT /v1/devicegroups/{groupId}`

The request body should be definition object:
```
{
  "displayName": ...
  "clauses": [
    {
      "key": ...
      "operator": ...
      "value": ...
    },
    ...
  ],
  "etag": ...
}
```

**Response**

If and only if the given group ID does not exist or the `etag` matches existing one, it upserts the group definition, returns 200 OK and the new definition object. Otherwise, it returns 409 Conflict.

# Delete device group

`DELETE /v1/devicegroups/{groupId}`

**Response**

It always return 200 OK