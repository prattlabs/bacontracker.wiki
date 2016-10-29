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
> GET /api/projects/projName  
> EXAMPLE: GET /api/prjects/bacontracker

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
> POST /api/projects/projName
> EXAMPLE: PUT /api/projects/bacontracker  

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
> POST /api/projects/projName
> EXAMPLE: DELETE /api/projects/bacontracker  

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