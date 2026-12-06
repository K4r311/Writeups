
---

This is a medium-rated CTF on Root-Me, in which we're asked to test an API endpoint. I immediately thought about a possible **BOLA/IDOR**, as these vulnerabilities are common in API challenges.

###  API Documentation

The challenge provides API documentation at `/static/swagger.json`.

After carefully reading it, I found that user data could be requested through:

`/api/user?userId={user-id}`

I also identified four interesting endpoints:

- `/api/signup`
    
- `/api/login`
    
- `/api/user`
    
- `/api/note`
    

The last one was only used to update a user's note, so I didn't give it much thought.

### Authentication

After enumerating the endpoints, I tried retrieving information from `/api/user`. However, the API returned **401 Unauthorized** errors, indicating that I wasn't authorized to make requests to this endpoint.

I then created an account through `/api/signup` and logged in through `/api/login. The application assigned me a cookie.

### Exploitation

I requested `/api/user?userId=2` and was able to retrieve data from the account I had just created.

I then tried modifying the `userId` parameter to `1`, but it didn't work.

After trying several variations, I eventually discovered that `/api/user/1` worked.

**And there it was: the flag.** 