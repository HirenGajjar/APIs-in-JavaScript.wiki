# Cat fact

## HTML 

```<h1>Facts</h1>
<button>Click</button>
<p id="fact"></p>
```

## Get button onClick Event
```
document.querySelector('button').addEventListener('click', () => {
    useFetch();
})
```
## Using fetch() and API Call, multiple then() to convert data and display on paragraph tag
```
async function useFetch() {
    try {
        await fetch('https://catfact.ninja/fact').then((data) => {
            return data.json();
        }).then((data) => {
            document.querySelector("#fact").innerHTML = data.fact;
        })

    } catch (err) { console.log(err); }
}
```
## Or using Axios
### Add CDN Link
```
<script src="https://cdn.jsdelivr.net/npm/axios@1.6.7/dist/axios.min.js"></script>
```
### Axios request and then() to convert data
```
async function useFetch() {
    try {
        await fetch('https://catfact.ninja/fact').then((data) => {
            return data.json();
        }).then((data) => {
            document.querySelector("#fact").innerHTML = data.fact;
        })

    } catch (err) { console.log(err); }
}
```