# Roadmap

**!! IMPORTANT NOTICE !!**  
The features are **NOT** guaranteed to ship with the specified version -> Feature order may change without notice.  
Release times are **NOT** guaranteed and may change without notice. 

All Points prefixed with Maybe are not known if they will be implemented with that version yet.

---

### Planned for v3.1
- Implement Cache First Approach with help of dumps, etc. (done)
- Add refounded nations to pending (done) 
- Revoke Permission Command (done)
- Generate a List of (EVC like OVC) amount: number of eligible voters (done)

- Get Nations that were endorsed by a nation (endorsed) (on cache only) (and nne too) (pending)
- Stats about success of manual and automatic recruitment -> - (send, skipped, failed, pending count) for total from dump and db  (pending)

### Planned for v3.2
- Allow nations to have multiple status
- Help Command
- Polls  
- Check if a nation is recruitable before adding to pending
- Pick random recruitable nations if there are no more new nations to recruit
- Add and Remove regions to recruit from.

- Maybe (- CleanUp of nation table (remove failed and skipped) on regular basis)  
- Maybe (- Introduce Basic RP Economy & Finance System)  

### Planned for v3.3
- Introduce Basic RP Economy & Finance System
- Activity Points for verified nations on NationStates activity and discord activity -> Extensive RP Economy Features
- SpamDetect/Report to Moderators (for discord & RMB)
- Maybe (- RMB <-> Discord Bridge)

## Later (unordered)
- Backing Up Logs of Channels using Discord Chat Exporter
- Introduce Citizenship Management
- Verify Nation ownership using Nation States Verification API: https://www.nationstates.net/pages/api.html#verification and possibly automatic role asignment, if verified. e.g. Role "Verified"
- UpdateTime Command for R/D  
(- Generate Spreadsheet for R/D)?
- Games (Werewolf)  
- RMB <-> Discord Bridge
- Assign and Revoke Roles
- Assign and Revoke Role permissions
- Move to MongoDB for more flexibility on data storage
