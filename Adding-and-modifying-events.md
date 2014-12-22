## The easy, recommended way to add events where there is a Red Hat speaker to the [Open Source Community Calendar](http://community.redhat.com/events//) 

Simply browse to the event on GitHub and click the "edit" button to edit
the file. (For quick reference: This year's events are located in the 
[2014 directory](https://github.com/OSAS/rh-events/tree/master/2014).)

If there's no file for your conference yet, you can 
[click on the "+" page icon to create a new file](https://github.com/OSAS/rh-events/new/master/2014). 
Please reference another file, 
look at [the simple example below](#wiki-quick-copy-and-paste-and-edit-template),
or consult the [extensive documentation on formatting](Formatting). 

The filename should be formatted like this: `FooConference Bar.yml` (spaces and dashes are allowed, StudlyCaps are encouraged, but underscores are slightly frowned upon). The filename is important for everyone editing the repository, but the conference name will be extracted from the data inside the file.

If you don't have commit access, GitHub will fork the repo where you can
edit the file in your own local copy. After saving the file, 
[send a pull request](https://help.github.com/articles/creating-a-pull-request) 
([detailed info](https://help.github.com/articles/using-pull-requests)). 
There's a button to do this at the top of the page of your own
personal "fork".

Please try to use [proper formatting](Formatting). (But don't worry if
it's not 100% correct — if there are errors, we'll fix them.)

### Quick copy-and-paste-and-edit template

In case you're creating a new event and want to use a quick 
copy-and-paste-and-edit template, you can start with this:

```yaml
name: CONFERENCE NAME HERE
location: SOMEPLACE, COUNTRY
start: 2013-11-31
end: 2013-11-31
description: |
  This is a Markdown block of text with conference info.

  Additional details about the conference are available
  [on the conference website](http://SOMECONFERENCE.ORG/).

talks:

- title: FIRST TALK
  speaker: SOME NAME
  start: 2013-11-31 11:00 PDT
  end: 2013-11-31 11:30 PDT
  description: |
    EDIT and ADD your own description here, using Markdown.
    Lists are supported, too:

    * Foo
    * Bar

- title: SECOND TALK
  speaker: SOMEBODY ELSE
  start: 2013-11-31 12:00 PDT
  end: 2013-11-31 12:30 PDT
  description: |
    EDIT and ADD your own description here, using Markdown.
```

* **Text should _not_ be in uppercase**, unless needed. Text is
only uppercase in the examples to make the it stand out a bit
more.
* Try to **keep the conference names short**. Do not put the year in
the conference name. Years are specified by folder and dates.
* If your event is virtually grouped instead of a conference 
(good for sessions on different dates, different locations, 
meetings on IRC, or videocasts), please
[format your events as a series](Formatting#wiki-series)
([example of a series](Formatting#wiki-series-1)).

For additional formatting information, including how to format
series and other information, please 
[read the formatting document](Formatting).

## Also acceptable

You may also [file a new issue](https://github.com/OSAS/rh-events/issues/new)
(also available: [new issue pre-filled with the above template](https://github.com/OSAS/rh-events/issues/new?body=name%3A%20CONFERENCE%20NAME%20HERE%0Alocation%3A%20SOMEPLACE%2C%20COUNTRY%0Astart%3A%202013-01-01%0Aend%3A%202013-01-01%0Adescription%3A%20|%0A%20%20This%20is%20a%20Markdown%20block%20of%20text%20with%20conference%20info.%0A%0A%20%20Additional%20details%20about%20the%20conference%20are%20available%0A%20%20[on%20the%20conference%20website]%28http%3A%2F%2FSOMECONFERENCE.ORG%2F%29.%0A%0Atalks%3A%0A%0A-%20title%3A%20FIRST%20TALK%0A%20%20speaker%3A%20SOME%20NAME%0A%20%20start%3A%202013-01-01%2011%3A00%20PDT%0A%20%20end%3A%202013-01-01%2011%3A30%20PDT%0A%20%20description%3A%20|%0A%20%20%20%20EDIT%20and%20ADD%20your%20own%20description%20here%2C%20using%20Markdown.%0A%20%20%20%20Lists%20are%20supported%2C%20too%3A%0A%0A%20%20%20%20*%20Foo%0A%20%20%20%20*%20Bar%0A%0A-%20title%3A%20SECOND%20TALK%0A%20%20speaker%3A%20SOMEBODY%20ELSE%0A%20%20start%3A%202013-01-01%2012%3A00%20PDT%0A%20%20end%3A%202013-01-01%2012%3A30%20PDT%0A%20%20description%3A%20|%0A%20%20%20%20EDIT%20and%20ADD%20your%20own%20description%20here%2C%20using%20Markdown.))
in [the issue tracker](https://github.com/OSAS/rh-events/issues).

Please use the [proper formatting](Formatting) still. Thanks!


If this looks intimidating, you may also contact
anyone with access to the repository directly (via email to the OSAS
list, for example). We'll be happy to help!
 