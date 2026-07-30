set ASSEMBLY_COMPANY=Your Company Name
set ASSEMBLY_PRODUCT=Your Custom Product Name
set ASSEMBLY_COPYRIGHT=Copyright © 2024 Your Company
set ASSEMBLY_DESCRIPTION=Custom application for student management
msbuild "SIMPLE CRUD IN VB AND MS ACCESS.sln" /p:Configuration=Release
```

### Complete Example

```cmd
set ASSEMBLY_TITLE=Student Management System
set ASSEMBLY_DESCRIPTION=Advanced student records management application
set ASSEMBLY_COMPANY=Acme Corporation
set ASSEMBLY_PRODUCT=Student Manager Pro
set ASSEMBLY_COPYRIGHT=Copyright © 2024 Acme Corporation
set ASSEMBLY_TRADEMARK=Student Manager is a trademark of Acme Corp
msbuild "SIMPLE CRUD IN VB AND MS ACCESS.sln" /p:Configuration=Release
```

## Building with MSBuild Properties

Alternatively, you can pass properties directly to MSBuild using the `/p:` flag:

```cmd
msbuild "SIMPLE CRUD IN VB AND MS ACCESS.sln" /p:Configuration=Release /p:Company="Your Company" /p:Product="Your Product"
```

### MSBuild Property Names

The following MSBuild properties can be used:

- `/p:AssemblyTitle="Your Title"`
- `/p:Description="Your Description"`
- `/p:Company="Your Company"`
- `/p:Product="Your Product"`
- `/p:Copyright="Your Copyright"`
- `/p:Trademark="Your Trademark"`

### Complete MSBuild Example

```cmd
msbuild "SIMPLE CRUD IN VB AND MS ACCESS.sln" /p:Configuration=Release /p:AssemblyTitle="Student Manager" /p:Company="Acme Corp" /p:Product="Student Manager Pro" /p:Copyright="Copyright © 2024 Acme" /p:Description="Student management system"
```

## Default Behavior

If environment variables or MSBuild properties are not set, the project will use the default values defined in the source code:

- **Title**: SIMPLE CRUD IN VB AND MS ACCESS
- **Description**: My Project
- **Company**: Created by: Joshua C. Magoliman
- **Product**: SIMPLE CRUD IN VB AND MS ACCESS
- **Copyright**: Copyright © 2018
- **Trademark**: *(empty)*

## Building for Different Environments

You can create batch scripts for different build configurations:

**build-production.cmd**
```cmd
@echo off
set ASSEMBLY_COMPANY=Production Company Inc.
set ASSEMBLY_PRODUCT=Student Management System
set ASSEMBLY_COPYRIGHT=Copyright © 2024 Production Company Inc.
set ASSEMBLY_DESCRIPTION=Production build of student management system
msbuild "SIMPLE CRUD IN VB AND MS ACCESS.sln" /p:Configuration=Release
```

**build-demo.cmd**
```cmd
@echo off
set ASSEMBLY_COMPANY=Demo Organization
set ASSEMBLY_PRODUCT=Student Management System - Demo
set ASSEMBLY_COPYRIGHT=Copyright © 2024 Demo Organization
set ASSEMBLY_DESCRIPTION=Demo version of student management system
msbuild "SIMPLE CRUD IN VB AND MS ACCESS.sln" /p:Configuration=Release
