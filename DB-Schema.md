# Database Schema

## `Spots`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
name  | string(50)  | not null  |
userId  | integer  | not null, foreign key, references users.id  |
photoUrl | string | url for the picture |
description | text | not null |

## `reviews`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
title  | string(50)  | not null  |
content  | text  | not null  |
userId | integer | foreign key references Users|
spotId | integer | foreign key references Spots|

## `users`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
username  | string  | not null, unique |
firstName  | string  | not null  |
lastName  | string  | not null |
hashedPassword  | string  | not null  |
email  | string  | not null, unique |

