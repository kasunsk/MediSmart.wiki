## Patient Function
### Add Patient
* API : `http://localhost:8282/patient/add` `POST`
* Sample Input : `{
    "nic":"874521V",
    "firstName":"test",
    "lastName":"test2",
    "dateOfBirth":"1990-03-25",
    "diabetes":0,
    "bloodPressure":0,
    "cholesterol":0,
    "allergy":0,
    "specialNote":"Nothing"
}`
* Sample Output : Empty,  **Status Code** : `**SUCCESS 200**`
* Error Scenario : * `{
    "status": "ALREADY_REPORTED",
    "timestamp": "2019-12-28T13:53:51.703",
    "message": "Patient Already Exist",
    "debugMessage": null,
    "subErrors": null
}` , **Status Code** : `**SUCCESS 208**`

### View All Patients
* API : `http://localhost:8282/patient` `POST`
* Sample Input : `{
    "pageNumber":0,
    "pageSize":10
}`
* Sample out put : `{
    "content": [
        {
            "nic": "123456V",
            "firstName": "Nimal",
            "lastName": "Blasuriya",
            "dateOfBirth": "95-05-12",
            "diabetes": true,
            "bloodPressure": false,
            "cholesterol": false,
            "allergy": false,
            "specialNote": "Nothing",
            "createdDate": "2019-12-21 00:07:25",
            "lastModifiedDate": null
        },
        {
            "nic": "1321561V",
            "firstName": "test",
            "lastName": "test2",
            "dateOfBirth": "1990-03-25",
            "diabetes": false,
            "bloodPressure": false,
            "cholesterol": false,
            "allergy": false,
            "specialNote": "Nothing",
            "createdDate": "2019-12-28 11:08:53",
            "lastModifiedDate": null
        }
    ],
    "pageable": "INSTANCE",
    "totalPages": 1,
    "totalElements": 5,
    "last": true,
    "first": true,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "size": 5,
    "number": 0,
    "numberOfElements": 5,
    "empty": false
}`