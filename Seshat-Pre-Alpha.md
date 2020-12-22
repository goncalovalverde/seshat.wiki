Thank you for joining the pre-alpha trial of Seshat, a team metrics app. 

The main focus of this tool is to help us coach teams by looking at real data and discuss it instead of only talking about perceptions.

Please bear in mind that this is still work in progress and several things could be failing, wrong, crashing etc. The metrics being extracted should be correct but this still needs to be validated.

It also assumes that the cards/issues are only going forward in the flow.  I.e. people are not moving back cards (if they are, probably this would be a good time to start talking with your teams to understand why that is happening)


# Installation

To be able to use the tool you will need to have:
* Python 3.8+
* Linux or OSX. 
* Windows 10 seems to be having some problems, but you can test this in WSL/WSL2

To install the application please go to the following github address and follow the readme instructions:
[https://github.com/goncalovalverde/seshat](https://github.com/goncalovalverde/seshat)

Please use Master branch since develop can be broken

If you need help setting it up, feel free to reach out to me in Linkedin or by mail to goncalo.valverde@gmail.com (you can also add me in hangouts)

# Feedback
Besides generic feedback I would also like to know from you if the data being extracted is correct or to know if any error occurred
## Issues, Feature requests etc

Besides reaching out to me, please use also the issues page [https://github.com/goncalovalverde/seshat/issues](https://github.com/goncalovalverde/seshat/issues)

## Feebdback form

After using the application, please provide also feedback in the following google form:
[https://forms.gle/4TNo532edjmisVFr7](https://forms.gle/4TNo532edjmisVFr7)

# Known Issues
## Trendline in Lead Time (Main Dashboard)
The label for the trendline in the Lead Time for some reason is not showing the values

## Firefox layout
The layout in Firefox is kind of weird. This is probably due to some problem in dash

## Blank charts
If there isn't any valid data for a chat it appears as blank
