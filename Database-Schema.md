### Users
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`firstName`| string | not null|
|`lastName`| string | not null|
|`email`| string| not null, unique|
|`hashedPassword` | string| not null|
|`salt` | string| not null|
|`city`| string| not null |
|`trainer`| boolean| not null|

*  ``

### Trainers
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`name`| string | not null, unique|
|`style` | string| not null|
|`certifications` | string| not null|
|`education` | string| |
|`bio` | string| not null|
|`gym` | string||
|`address` | string| not null|
|`website` | string||
|`email` | string| not null|
|`phoneNumber` | int| |


### Reservations
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null, primary key|
|`userId`| integer | not null, foreign key|
|`trainerId`| integer| not null, foreign key|
|`type` | string| not null|
|`bookTime`| datetime| not null |
|`bookDate`| datetime| not null|

* 

### Reviews
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null, primary key|
|`userId`| integer | not null, foreign key|
|`trainerId`| integer| not null, foreign key|
|`review` | string| not null|
|`stars`| int| not null |
|`overall`| int| not null|
|`knowledge`| int| not null|
|`professionalism`| int| not null|
|`wouldRefer`| int| not null|

### Favorites
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null, primary key|
|`userId`| integer | not null, foreign key|
|`trainerId`| integer| not null, foreign key|

![](file:///C:/Users/klein/OneDrive/Pictures/database%20schema.png)