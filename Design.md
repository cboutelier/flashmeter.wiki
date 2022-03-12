# Concepts used on the project

## Timer service
Timer service is a utility object that allows callbacks to be fired at regular intervals, as well as start and end event callbacks.
A duration and frequency are provided.
### Exemple:
When the mode 'flash' is in use, a progress bar is shown to indicate how much time remains before quiting the mode. The tick method is used to command a redraw of the progress bar. At the end, the end callback is fired to change the page.
