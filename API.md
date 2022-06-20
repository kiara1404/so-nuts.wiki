```js
// getToken
fetch('https://sonuts.chippr.dev/api/Token', {
    method: 'POST',
    headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({ email: 'participant@local' })

}).then(res => res.json())
// .then(data => console.log(data))


let token = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoiZjQ3OTNkZTItMjRiOS00NjNiLTgzN2MtNGEwMWJjNWYwZDZlIiwicm9sZSI6IlBhcnRpY2lwYW50IiwibmJmIjoxNjU1NzU3MDAxLCJleHAiOjE2NTYzNjE4MDEsImlhdCI6MTY1NTc1NzAwMSwiaXNzIjoiU29udXRzIiwiYXVkIjoiU29udXRzIn0.I6lJL4ySRlY6BmF1bIkeU9lklASdI67Wiyr7QFH4Mio'

fetch('https://sonuts.chippr.dev/api/questionnaireResponses', {
    method: 'POST',
    headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}`
    }

}).then(res => res.json())
.then(data => console.log(data))

```