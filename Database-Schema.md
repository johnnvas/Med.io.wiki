![](https://files.slack.com/files-pri/T03GU501J-F0248MLQ16Y/image-removebg-preview__2_.png)


### `users`
|  column name      | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| firstName         | string    | not null                  |
| lastName          | string    | not null                  |
| email             | string    | not null, unique          |
| dob               | date      | not null,                 |
| medicalconditions | string    | not null                  |
| hashedPassword    | string    | not null                  |
| created_at        | timestamp | not null                  |
| updated-at        | timestamp | not null                  |


### `doctors`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| firstName      | string    | not null                  |
| lastName       | string    | not null                  |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |


### `diagnosis`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| doctorId       | integer   | not null, foreign key     |
| userId         | integer   | not null, foreign key     |
| patientcardId  | integer   | not null, foreign key     |
| comment        | text      | not null,                 |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |


### `patientcard`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id        | integer   | not null, foreign key     |
| diagnosisId    | integer   | not null, foreign key     |
| upperbody      | string    | not null                  |
| lowerbody      | string    | not null                  |
| comment        | text      | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |
