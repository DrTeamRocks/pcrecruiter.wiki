## What need for start

```php
require_once "vendor/autoload.php";
use DrTeam\PCRecruiter\PCRecruiter;

// Enable the class
$pcr = new PCRecruiter();

// Parameters for PCR
$pcr->user = '[USERNAME]';
$pcr->pass = '[PASSWORD]';
$pcr->database = '[DBNAME].[POOLNAME]';
$pcr->app = '[APPID]';
$pcr->key = '[APIKEY]';
```

## How to receive the token

```php
// Get toket for current session
$response = $pcr->getAccessToken();
$pcr->token = $response['message']->SessionId;
```

## How to get all jobs from PCR

```php
// Get all jobs from PCR board
$response = $pcr->getPositions();
$jobs = $response['message']->Results;
```

## How to get details about job by ID

```php
$job_response = $pcr->getPositionsByID($job_id);
$job_info = $job_info['message'];
```