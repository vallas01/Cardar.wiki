# Database Schema

## **`users`** 
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | Not Null, primary key  | 
| UserName  | String  | Not Null, Unique  |
| Name  | String  | Not Null  |
| Email  | String  | Not Null, unique  |
| Bio  | String  |   |
| CreatedAt  | Timestamp  | Not Null  |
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

## **`comments`**
***
| Column Name | Data Type | Details |
| ------------- | ------------- | ------------- | 
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
