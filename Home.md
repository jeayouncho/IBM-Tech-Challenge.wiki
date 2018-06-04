# airline_ticket_system

airline ticket system

# Models
Assets:
1. Airflight
2. Ticket 
    * Properties
      * seat
      * classType (eco, business, firstclass)
      * departTime
      * arivalTime
      * departLoc
      * arrivalLoc
      * price
      * owner
      * forsale (true or false)
      * price
      * originalPrice

# Participants:
1. Airline
2. Client
3. Agency

# networks

<pre>
    +--------- Airline ---------------+
    |             |                   |
    |             |                   |
  Alice -------- Bob ----------- Agency (David)
    |             |                   |
    |             |                   |
    +-------------+-------------------+
</pre>

# use cases

## airline posts tickets for sale
Ticket assets are created.

## individual customer purchases tickets from airline

> Alice <----> Airline

1. Alice searches tickets
For example, Toronto to New York, June 6.
Only the tickets that `forsale=true` are returned.

Two kinds of tickets are listed:
one is owned by the airline (the issuer), the others are owned by the individuals.

2. Alice buys a ticket

```
ticket.forsale = false
ticket.owner = alice
alice.balance -= ticket.price
airline.balance += ticket.price
```

## Bob buys a ticket through Agency (David)

> Bob <----> Agency (David) <----> Airline

1. agency searches tickets

2. agency buys a ticket for Bob

```
ticket.forsale = false
ticket.owner = bob
bob.balance -= (ticket.price + agency_fees(ticket.price))
airline.balance += ticket.price
agency.balance += agency_fees(ticket.price)
```

## Alice posts a ticket for sale

> Alice <----> Airline

```
ticket.forsale = true
```

### Alice updates the sale price
```
if (ticket.owner == alice):
    if (newprice <= ticket.price):
        ticket.price = newprice
```

Ideally, Alice can even start an auction, but we do not implement it in the demo.

## Bob buys a ticket from Alice

> Bob <----> Alice <....> Airline

By searching, Bob finds a ticket selling by Alice, then he decides to buy it.

```
ticket.forsale = false
ticket.owner = bob
bob.balance -= ticket.price
alice.balance += (ticket.price - resaleFees(ticket.price, ticket.originalPrice))
airline.balance += resaleFees(ticket.price, ticket.originalPrice)
```

Airline may get some money through the transaction, depending on the resale
policy that is captured in the function `resaleFees()`.

## airline updates ticket price
```
if (ticket.owner == airline):
    ticket.price = newprice
```