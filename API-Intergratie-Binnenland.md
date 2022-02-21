## Hoe maak ik gebruik van jullie API als hetzelfde land?
Vooralsnog is het vrij simpel om als hetzelfde land informatie op te vragen van de landserver. Dit komt omdat er vooralsnog geen certificaten worden gebruikt bij het contact leggen tussen de interne banken en de landserver.
Hoewel dit momenteel zo is, is er een aanwezige kans dat dit veranderd om de verbinding veiliger te maken. We raden je dus ook aan om af en toe te kijken of er nieuwe releases uit zijn.


### Wat kan je momenteel doen?
- [POST] Iemands huidige balans opvragen
- [POST] Geld van een specifieke rekening halen
- [POST] Geld aan een specifieke rekening toevoegen
- [GET]  Huidige transactie status opvragen
- [POST] Huidige transactie status veranderen
### In development
- [GET]  GUI opvragen

### Hoe werkt het momenteel?

**[POST] Iemands huidige balans opvragen**
```js
{
     userid:requested_userid
}
```
``PATH``: ``/balance/post``

**[POST] Geld van een specifieke rekening halen**
```js
{
     userid:requested_userid,
     withdrawAmount:requested_withdrawAmount
}
```
``PATH``: ``/withdraw/post``

**[POST] Geld aan een specifieke rekening toevoegen**
```js
{
     userid:requested_userid,
     depositAmount:requested_depositAmount
}
```
``PATH``: ``/deposit/post``

**[GET] Huidige transactie status opvragen**
<br> ``PATH``: ``/state/get?transactionId=requested_transactionId``

**[POST] Huidige transactie status veranderen**
```js
{
     transactionId:requested_transactionId,
     newState:requested_newState
}
```
``PATH``: ``/state/post``

### APIs In development
**[GET] Vraag GUI op**
<br> ``PATH``: ``/graphical``