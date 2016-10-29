## Misc
### Login
> POST /api/login  

BODY  
```
{
	"form-username": <username>,
	"form-password": <password>
}
```
RESPONSE BODY  
```
{
	"username": <username>,
	"projects": <array of project objects>,
	"colabProjects": <array of project objects>
}
```

### Logout
> GET /api/logout  

BODY  
```
{
	"form-username": <username>,
	"form-password": <password>
}
```

### Signup
> POST /api/signup  

BODY  
```
{
	"form-username": <username>,
	"form-password": <password>,
	"form-password2": <confirmed password>
}
```
RESPONSE BODY  
```
{
	"username": <username>,
	"projects": <array of project objects>,
	"colabProjects": <array of project objects>
}
```

## Projects
### Get a project
> GET /api/projects?pname=name  
> EXAMPLE: GET /api/prjects/?pname=bacontracker

RESPONSE BODY  
```
{
	"name": <project name>,
	"description": <the project description>,
	"issues": <array of issue objects>
}
```

### Post a project
> POST /api/projects  

BODY  
```
{
	"pname": <unique project name>,
	"pdescription": <a project description>
}
```
RESPONSE BODY  
```
{
	"name": <project name>,
	"description": <the project description>,
	"issues": <array of issue objects>
}
```

### Put a project
> PUT /api/projects?pname=name  
> EXAMPLE: PUT /api/projects?pname=bacontracker  

BODY  
```
{
	"pname": <unique project name>,
	"pdescription": <a project description>
}
```
RESPONSE BODY  
```
{
	"name": <project name>,
	"description": <the project description>,
	"issues": <array of issue objects>
}
```

### Delete a project
> DELETE /api/projects?pname=name  
> EXAMPLE: DELETE /api/projects?projName=bacontracker  

RESPONSE BODY  
```
{
	"name": <project name>,
	"description": <the project description>,
	"issues": <array of issue objects>
}
```
## Issues
### Get an issue
> GET /api/projects?pname=name&inum=issue_number  
> EXAMPLE: GET /api/projects?pname=bacontracker&inum=13  

RESPONSE BODY  
```
{
	"title": <issue name>,
	"description": <the issue description>,
	"number": <the issue number within the project>,
	"state": <enumerator for resolved, open, closed, etc>,
	"assignee": <the username of the assignee>,
}
```

### Post an project
> POST /api/projects

BODY  
```
{
	"ititle": <title of the issue>,
	"idescription": <description of the issue>
}
```
RESPONSE BODY  
```
{
	"title": <issue name>,
	"description": <the issue description>,
	"number": <the issue number within the project>,
	"state": <enumerator for resolved, open, closed, etc>,
	"assignee": <the username of the assignee>,
}
```

### Put an issue
> PUT /api/projects?pname=name&inum=issue_number  
> EXAMPLE: PUT /api/projects?pname=bacontracker&inum=13  

BODY  
```
{
	"ititle": <title of the issue>,
	"idescription": <description of the issue>
	"istate": <enumerator for resolved, open, closed, etc>,
	"iassignee": <the username of the user assigned to the issue>
}
```
RESPONSE BODY  
```
{
	"title": <issue name>,
	"description": <the issue description>,
	"number": <the issue number within the project>,
	"state": <enumerator for resolved, open, closed, etc>,
	"assignee": <the username of the assignee>,
}
```

### Delete an issue
> DELETE /api/projects?pname=name&inum=issue_number  
> EXAMPLE: DELETE /api/projects?pname=bacontracker&inum=13  

RESPONSE BODY  
```
{
	"title": <issue name>,
	"description": <the issue description>,
	"number": <the issue number within the project>,
	"state": <enumerator for resolved, open, closed, etc>,
	"assignee": <the username of the assignee>,
}
```
## Current User
### Get the Current User
> GET /api/currentUser  

RESPONSE BODY  
```
{
	"username": <username>,
	"projects": <array of project objects>,
	"colabProjects": <array of project objects>
}
```

### Put the Current User
> PUT /api/currentUser  

BODY
```
{
	uname: <new username>
	... (We can add other fields here later)
{
```
RESPONSE BODY  
```
{
	"username": <username>,
	"projects": <array of project objects>,
	"colabProjects": <array of project objects>
}
```