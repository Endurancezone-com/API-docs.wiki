# OData Query Examples

This file contains common OData query examples that are referenced in the API documentation.

## Common OData Parameters

### $filter
Filter results based on conditions:
```
$filter=IsActive eq true
$filter=Email eq 'user@example.com'
$filter=contains(Email, 'test')
$filter=CreatedAt gt 2024-01-01
```

### $select
Select specific properties:
```
$select=Id,Email,FirstName
```

### $expand
Expand related entities:
```
$expand=User
$expand=User,Reward
$expand=User($expand=AccountsUsersOrgUnits)
$expand=User($expand=AccountsUsersOrgUnits($expand=OrgUnit))
```

### $orderby
Sort results:
```
$orderby=CreatedAt desc
$orderby=Email asc
$orderby=LastName,FirstName
```

### $top and $skip
Pagination:
```
$top=50&$skip=0    // First page
$top=50&$skip=50   // Second page
```

### $count
Include total count:
```
$count=true
```

## Combined Examples

### Users
```
// Get active users with org units
/odata/Users?$filter=IsActive eq true&$expand=AccountsUsersOrgUnits

// Search by email
/odata/Users?$filter=contains(Email, 'test')&$select=Id,Email,FirstName

// Get users with org units and their details
/odata/Users?$expand=AccountsUsersOrgUnits($expand=OrgUnit)&$count=true
```

### Tracking Logins
```
// Get recent logins with user details
/odata/TrackingLogins?$orderby=LoginTime desc&$top=100&$expand=User

// Get logins with user org units
/odata/TrackingLogins?$expand=User($expand=AccountsUsersOrgUnits)

// Filter by date
/odata/TrackingLogins?$filter=LoginTime gt 2024-01-01&$count=true
```

### Tracking Activities
```
// Get activities with user and reward
/odata/TrackingActivities?$expand=User,Reward

// Get activities for specific reward
/odata/TrackingActivities?$filter=RewardId eq 123&$expand=User

// Get recent activities with full details
/odata/TrackingActivities?$orderby=CreatedAt desc&$top=50&$expand=User($expand=AccountsUsersOrgUnits)
```

### Tracking Impressions
```
// Get impressions with user and reward
/odata/TrackingImpressions?$expand=User,Reward

// Filter by date range
/odata/TrackingImpressions?$filter=CreatedAt gt 2024-01-01 and CreatedAt lt 2024-12-31

// Get impressions with full user details
/odata/TrackingImpressions?$expand=User($expand=AccountsUsersOrgUnits($expand=OrgUnit))
```

## Cache Information

Cached endpoints (Users, TrackingActivities, TrackingLogins, TrackingImpressions) include a `CachedAt` field showing when the data was cached:
```json
{
  "Id": 123,
  "Email": "user@example.com",
  "CachedAt": "2025-11-13T10:00:00Z"
}
```

Data is cached for 30 minutes. Use `/api/cache/clear` endpoints to manually invalidate cache.
