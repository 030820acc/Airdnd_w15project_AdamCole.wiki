# Database Schema

## `Spots`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
name  | string(50)  | not null, name of list  |
userId  | integer  | not null, foreign key, references users.id  |
photoUrl | string | url for the picture |
description | text | not null |

## `tasks`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
taskName  | string(50)  | not null, name of task  |
listId  | integer  | not null, foreign key, references lists.id  |

## `users`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
id  | integer  |  not null, primary key  |
username  | string  | not null, unique, username of user |
firstName  | string  | not null, first name of user  |
lastName  | string  | not null, last name of user  |
hashedPassword  | string  | not null, hashedPassword  |
email  | string  | not null, unique, email  |

