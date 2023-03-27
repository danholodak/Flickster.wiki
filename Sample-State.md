state shape is flat
keys in camelCase
all keys accessable in schema
store entities by IDs
no duplicate data
no nested data
should closely resemble schema
joins table gets its own slice of state

all object notation

```javascript
{
    entities:{
        users:{
            1:{
                id: 1, 
                name: "John Smith",
                displayName: "jsmitty12",
                email: "jsmitty@yahoo.com",
                photoIds:[1,3],
                commentIds:[2]
            },
            2:{
                id: 2,
                name: "Jan Neric",
                displayName: "jnerrys",
                email: "j.neric@yahoo.com",
                photoIds:[2],
                commentIds:[1]
            }
        },
        photos:{
            1:{
                id: 1,
                title: "big landscape",
                userId: 1,
                img_url: "https://images.unsplash.com/photo-1506744038136-46273834b3fb?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxleHBsb3JlLWZlZWR8MXx8fGVufDB8fHx8&w=1000&q=80",
                commentIds[1],
            },
            2:{
                id: 2,
                title: "just a portrait",
                userId: 2,
                img_url: "https://img.freepik.com/free-photo/portrait-white-man-isolated_53876-40306.jpg?w=2000"
                commentIds: [],

            }, 
            3:{
                id: 3,
                title: "a picture of a frog!",
                userId: 1,
                img_url: "https://mymodernmet.com/wp/wp-content/uploads/2022/01/how-to-draw-a-frog-thumbnail.jpg",
                commentIds:[2]

            }
        }, 
        comments:{
            1:{
                id:1,
                commenterId: 2,
                photoId: 1,
                content: "I like that mountain!!"
            },
            2:{ 
                id:2,
                commenterId: 1,
                photoId: 3,
                content: "An exquisite boy"

            },
        }
        session:{
            currentUser: 2
        }
    }
}
```

