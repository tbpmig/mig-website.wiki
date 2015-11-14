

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
These are individual items of policy that have been adopted by some part of the chapter authorized to do so. The binding language is that which is contained in the language attribute, and influenced by the meta-data options. There are additional meta-data points that clarify who the policy effects, what it is regarding, and if it is active, that allow for searching, filtering, etc.
> 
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
