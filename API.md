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


let token = process.env.SECRET_KEY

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