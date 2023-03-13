Tijdens het bouwen van deze website heb ik gebruik gemaakt van Node.JS. De bedoeling dit project was om een squad page te maken waarin de data uit een API komt. Deze is hier te vinden: [FDND Squad API](http://whois.fdnd.nl/). Door code zoals hieronder beschreven is het mij gelukt data te fetchen uit een JSON bestand.

```js
const url = 'https://whois.fdnd.nl/api/v1/squad/'

app.set("view engine", "ejs");
app.set("views", "./views");

app.use(express.static("public"));

app.get('/', function (request, response) {
  console.log(request.query.squad)

  let slug = request.query.squad || 'squad-a-2022'
  let orderBy = request.query.orderBy || 'name' + '&direction=ASC'
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC'

  fetchJson(squadUrl).then((data) => {
    response.render('index', data)
  })
});
```