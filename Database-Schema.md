

## **`users`** 
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | Not Null, primary key  | 
| username  | String  | Not Null, Unique  |
| hashedPassword | bytea | not null  |
| firstName  | String  | Not Null  |
| lastName  | String  | Not Null  |
| Email  | String  | Not Null, unique  |
| Bio  | String  |   |
| State  | String  | Not Null  |



## **`Post`**
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- | 
| id  | integer  | Not Null, primary key  |
| Name  | String  | Not Null  |
| Model  | string  | Not Null  |
| Make  | string  | Not Null  |
| Year  | integer  | Not Null  |
| Color  | String  | Not Null  |
| Accidents | integer | not null  |
| Features | string | not null  |
| Description  | string | not null  |
| OwnerId | integer | not null, foreign key |

OwnerId references **`users`** id  

## **`comments`**
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- | 
| id  | integer  | primary key, not null  |
| message  | string | not null  |
| PostId | integer | not null, foreign key  |
| OwnerId | integer | not null, foreign key  |

PostId references **`posts`** id  
OwnerId references **`users`** id  


## **`images`**
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- | 
| id  | integer  | not null, primary key  |
| path | string | not null  |
| name | string | not null  |
| PostId | integer | not null, foreign key  |

PostId references **`posts`** id  
UserId references **`users`** id  
