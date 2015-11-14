

# Floating Functions
`pack_officers_for_term(term):` TODO

`default_term():` TODO

# Models

## Award

## AwardType

## BackgroundCheck

## CommitteeMember

## CompiledProjectReport

## Distinction

## GoverningDocument

## GoverningDocumentType

## MeetingMinutes

## NonEventParticipantAlt

## NonEventProject

## NonEventProjectParticipant

## Officer



## Policy
>(Under Construction)  
### Attributes
**adopted_by**: Choice Field. Who adopted the policy  
* `A`: Advisory Board  
* `O`: Officer Corps  
* `C`: Chapter Membership  
>
**adopted_date**: Date Field. The date on which the policy was formally adopted.    
**category**:  Choice Field. What activity of the chapter does the policy pertain to  
* `M`: Membership  
* `L`: Leadership
* `A`: Activities  
* `I`: Image  
* `F`: Finances  
>
**effective_until**:  Date Field (optional). Date on which the policy ceases to have effect.
**language**: Text Field. Actual policy language of the policy.  
**original_intent**: Text Field (optional). Extra non-binding explanation about why the policy was adopted or what problem it intends to solve  
**scope**: Choice Field. Who the policy affects  
* `AB`: Advisory Board  
* `OC`: Officer Corps  
* `OT`: Individual Officer Team    
* `IO`: Individual Officer    
* `AC`: Actives (initiated members)  
* `EL`: Electees and Candidates      
* `M`: All members (actives, electees, candidates)    



## ProjectReport

## ProjectReportHeader

## Publication

## Website Article
