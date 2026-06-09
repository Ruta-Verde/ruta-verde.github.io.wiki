### Schema ###
_[Supabase Schema](https://supabase.com/dashboard/project/wtwvdfrngbsicwvythxs/database/schemas)_

Key points: 
Admins are a global role.
Volunteers/Leaders are event-specific roles.
Leaders can accumulate volunteer stats.
Admins can accumulate volunteer and leader stats.


Supported Functionality:
* Query overall per Volunteer stat (trees planted, hours volunteered)
  * Query by event-volunteer stats (trees planted/hours volunteered per event)
* Query per Leader stats (events managed, total tree plantings overseen, total volunteer hours overseen)
  * Query by event-leader stats (trees planted/hours overseen per event
* Query per Admin stats (Access to all data) 
