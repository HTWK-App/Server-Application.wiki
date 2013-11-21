## Information

* get information about all possible actions

`curl -XGET http://localhost:8080/app/info`

### Staff
* get information for **ALL** the staff/professors

`curl -XGET http://localhost:8080/app/info/staff`

* get information for **a special** staff-member/professor

`curl -XGET http://localhost:8080/app/info/staff/{cuid}`

* get **detailed** information **a special** the staff-member/professor

`curl -XGET http://localhost:8080/app/info/staff/{cuid}/detailed`

### Buildings
* get information for **ALL** buildings

`curl -XGET http://localhost:8080/app/info/building`

* get information for **a special** building

`curl -XGET http://localhost:8080/app/info/building/{id}`

### Sports
* get information for **ALL** sport courses

`curl -XGET http://localhost:8080/app/info/sport`

* get information for **a special** sport course

`curl -XGET http://localhost:8080/app/info/sport/{id}`

* get **detailed** information for **a special** sport course

`curl -XGET http://localhost:8080/app/info/sport/{id}/detailed`

## News

* get default rss feeds 

`curl -XGET http://localhost:8080/app/news`

## Mensa

## Timetable

## Qis

## Mail