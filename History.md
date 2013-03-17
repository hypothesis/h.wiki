For discussions about how to view annotations that one or more users have made, across one or more documents, over time.

## Use Cases
There are multiple situations in which a user might want to view his past annotations.

### Case #1
The user is looking for an annotation made recently, possibly minutes ago, without having to go through the browser history, and find the relevant page and section.

### Case #2
The user is looking for a document, or wants to get a quick overview of recently annotated pages, again without having to go through the whole browser history. 

The user in Case #2 is probably looking for an annotation further in the past than in Case #1, and is probably mostly interested in annotations in general from that particular document.

### Case #3
The user is interested in annotations made by a particular person or group, not himself. 

Note that again Case #1 and Case #2 apply, as the user may be interested either in a particular, recent annotations made by the other group, or otherwise in a particular document. 

## Whose History?
Case #3 shows that the use case of viewing *other* people's history is not much different from that of viewing your *own* history. The discussion below therefore assumes the user is interested in his own annotation history.

## Grouping 
Grouping is determined by what is important: individual annotations or documents. 

#### (1) Group by Date: No Grouping
#### (2) Group by Date: Day, Week, Month, Etc. - Single Level
|- Last Month  
|- 3/2013  
|- 2/2013  
| - - |- Annotation #1  
| - - |- Annotation #2  
| - - |- ...  
| - - |- Annotation #N  
|- ...  
|- 10/2012  
|- ...  

#### (3) Group by Date: by day, week, month, etc. - Multiple Levels

|- 2010  
|- 2009  
| - |- December  
| - |- November  
| - - - |- Annotation #1  
| - - - |- Annotation #2  
| - - - |- ...  
| - - - |- Annotation #N  
| - |- ...  
|- 2009  
|- 2010  

For *Use Case #2*, annotations should be grouped by document. Clicking on the document node will display the individual annotations on that document as child nodes to the main document node. 

These child nodes might be grouped according to one of (1)-(3)

## Sorting
For a History, annotation or document groups should be sorted by date, by default *descending*. 

It also makes sense to sort the annotations grouped by document, by date, descending.

## UI
The required UI components therefore are:

*Checkbox*: Group by Document

* **Option #1**: Not grouped by date
* **Option #2**: Combobox: *ONE* of: Group by hour, day, week, month, year
* **Option #3**: Five checkboxes: Group by hour, day, week, month, year
* **Option #4**: Items automatically grouped by *just* year and month if the user scrolls far enough into the past

Option #3 seems most reasonable?