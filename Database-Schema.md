

## **`users`** 
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | Not Null, primary key  | 
| UserName  | String  | Not Null, Unique  |
| password | bytea | not null  |
| Name  | String  | Not Null  |
| Email  | String  | Not Null, unique  |
| Bio  | String  |   |
| Joined On  | Timestamp  | Not Null  |
| State  | String  | Not Null  |



## **`cars`**
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- | 
| id  | integer  | Not Null, primary key  |
| Model  | string  | Not Null  |
| Make  | string  | Not Null  |
| Year  | integer  | Not Null  |
| Color  | String  | Not Null  |
| Name  | String  | Not Null  |
| Accidents | integer | not null  |
| Extra Features | string | not null  |
| Description  | string | not null  |
| ImageId | integer | not null, foreign key |
| UpvoteId | integer | not null, foreign key  |
| OwnerId | integer | not null, foreign key |

ImageId references **`images`** id  
OwnerId references **`users`** id  

## **`comments`**
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- | 
| id  | integer  | primary key, not null  |
| message  | string | not null  |
| CarId | integer | not null, foreign key  |
| OwnerId | integer | not null, foreign key  |

CarId references **`cars`** id  
OwnerId references **`users`** id  


## **`images`**
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- | 
| id  | integer  | not null, primary key  |
| path | string | not null  |
| name | string | not null  |
| CarId | integer | not null, foreign key  |
| UserId | integer | not null, foreign key  |

CarId references **`cars`** id  
UserId references **`users`** id  
