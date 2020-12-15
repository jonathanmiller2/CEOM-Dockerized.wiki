## General Use
The structure of the html template files on this website makes heavy use of Django template block tags, which are intricate and can be confusing.  
This is the basics of how they work. Named blocks in a template will be overwritten by whatever other template extends it.   
For example, say we have these two files:  

Parent.html:
```
{% block i_am_a_named_block_of_content %}
	<p>Hello World!</p>
{% endblock %}
```

Child.html:
```
{% extends "Parent.html"}

{% block i_am_a_named_block_of_content %}
	<p>I am replacing the content of the parent file</p>
{% endblock %}
```
In this example, requesting parent.html will show `Hello world!`, but requesting child.html will _only_ show `I am replacing the content of the parent file`.

## Usage on the EOMF Website

In base.html, at the time of writing, there is this block of html:

```
{% block container %}
<div class="row">
    {% block sidebar_span %}
    <div class="span2">
        {% block sidebar %}
        <div class='card sidebar-nav span12'>
            <ul class="nav nav-list sidebar-list">
		{% block left_menu %}
                {% endblock %}
            </ul>
        </div>
        {% endblock %}
        {% block sidebar_extra %}{% endblock %}
    </div>
    {%endblock%}
    {% block content_with_span10 %}
    <div id='content' class="span10">
        {% block content %}
        {% endblock %}
    </div>
    {% endblock %}
</div>
{% endblock %}
```

This structure is set up in such a way that the layout of having a left navigation menu and content block can be used for multiple pages, but not all pages.

Various other pages overwrite different parts of this structure. For example, the home page does not have a left menu, so it overwrites the outermost "container" block with it's own container block, ignoring the shown container block. The "About Us" page, on the other hand, does have a left menu, so it overwrites at the content and left_menu blocks, rather than at the container block.

The various block levels allow us to overwrite the template in different ways depending on the requirements of the page, which is a recurring theme in many of the templates throughout this project.