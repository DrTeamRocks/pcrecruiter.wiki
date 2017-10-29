## Class `Token`
* get()
* delete()

## Class `Candidates`
* get($id = null, $parameters = [])
* create($candidate = [])
* update($id, $candidate = [])
* delete($id)
* getAttachments($cid, $aid = null, $parameters = [])
* createAttachments($cid, $aid = null, $attachments = [])
* updateAttachments($cid, $aid, $attachments = [])
* getActivities($id, $parameters = [])
* createActivities($id, $activity = [])
* getResumes($id, $parameters = [])
* createResumes($id, $resume = [])
* updateResumes($id, $resume = [])
* getBlinded($id, $parameters = [])
* createBlinded($id, $resume = [])
* updateBlinded($id, $resume = [])
* getActivitiesAll($id = null, $parameters = [])
* getDistinctFields($parameters = [])

## Class `Companies`
* get($id = null, $parameters = array())
* create($companies = [])
* update($id, $companies = [])
* delete($id)

## Class `Interviews`
* get($id = null, $parameters = [])
* create($interviews = [])

## Class `Placements`
* get($id = null, $parameters = [])
* post($placements = [])

## Class `Positions`
* get($id = null, $parameters = [])
* create($positions = [])
* update($id, $positions = [])
* delete($id)

## Class `RollupLists`
* get($code = null, $params = [])
* create($rolluplists = [])
* update($code, $rolluplists = [])

## Class `Users`
* get($username = null, $parameters = [])
