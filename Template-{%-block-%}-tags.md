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

The details of this block will change drastically between now and when someone else reads this. However, the structure will remain mostly the same. This structure is set up in such a way that the layout of having a left navigation menu and content block can be used for multiple pages, but not all pages.

Various other pages overwrite different parts of this structure. For example, the home page does not have a left menu, so it overwrites the outermost "container" block with it's own container block, ignoring everything shown above. The "About Us" page, on the other hand, does have a left menu, so it overwrites at the content and left_menu blocks, rather than at the container block.

The various block levels allow us to overwrite the template in different ways depending on the requirements of the page, which is a recurring theme in many of the templates throughout this project.