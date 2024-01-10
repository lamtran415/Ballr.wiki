## Ballr Store Shape:

```js
store = {
  session: {
    id,
    email,
    first_name,
    last_name,
    Albums: [albums]
  },
  photos: {
    [photoId]: {
      user_id,
      title,
      description,
      url,
      User: {
        first_name,
        last_name
      }
     }
    },
  comments: {
    [commentId]: {
        user_id,
        photo_id,
        comment,
        User: {
          first_name,
          last_name
        },
    }
  },
 albums: {
    [albumId]: {
        user_id,
        name,
        description,
        User: {
          first_name,
          last_name
        },
        Photos: [photos],
    },
 tags: {
    [tagId]: {
        tag_name,
        Photos: [photos]
    }
}
```