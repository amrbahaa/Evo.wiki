Angular Client App Structure:
src
|- app
|	|- layout
|	|	|- layout.module.ts
|	|	|- top-navigation.controller.ts|html|css|spec.ts
|	|- auth
|	|	|- state
|	|	|- auth.module.ts
|	|	|- auth-routing.module.ts
|	|	|- auth.service.ts|spec.ts
|	|	|- login.controller.ts|html|css|spec.ts
|	|- profile
|	|	|- state
|	|	|- profile.module.ts
|	|	|- profile-routing.module.ts
|	|	|- profile.controller.ts|html|css|spec.ts
|	|	|- profile.service.ts|spec.ts
|	|- assessment
|	|	|- state
|	|	|- assessment.module.ts
|	|	|- assessment-routing.module.ts
|	|	|- assessments-list.controller.ts|html|css|spec.ts
|	|	|- invite.controller.ts|html|css|spec.ts
|	|	|- assessment.controller.ts|html|css|spec.ts
|	|	|- assessment.service.ts|spec.ts
|	| state
|	|	|- actions|effects|types|reducers
|	|- app.component.ts|html|css|spec.ts
|	|- app.module.ts
|	|- app-routing.module.ts
|- assets
|	|- data
|	|- kpis.json
|	|- positions.json