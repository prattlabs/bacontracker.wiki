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

### Whoami
> GET /api/whoami  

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
> GET /api/projects?projName=name  
> EXAMPLE: GET /api/prjects/?projName=bacontracker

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
	"projName": <unique project name>,
	"projDescription": <a project description>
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
> PUT /api/projects?projName=name  
> EXAMPLE: PUT /api/projects?projName=bacontracker  

BODY  
```
{
	"projName": <unique project name>,
	"projDescription": <a project description>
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
> DELETE /api/projects?projName=name  
> EXAMPLE: DELETE /api/projects?projName=bacontracker  

BODY  
```
{
	"projName": <unique project name>,
	"projDescription": <a project description>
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
## Issues

## Users