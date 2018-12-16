# How to use Hubspot Connector in Twig templates


## Basic example

```twig 
{# List out all blogs in your Hubspot Portal #}
{% for blog in craft.hubspot.getBlogs() %}
    <a href="{{ blog.root_url }}">
        <h4>{{ blog.id }} - {{ blog.name }}</h4>
    </a>
    {# List out all blog posts in that blog #}
    {% for post in  craft.hubspot.getBlogPosts(blog.id) %}
        <hr>
        <article>
            <h5>
                <a href="{{ post.published_url }}">
                    {{ post.html_title }}
                </a>
            </h5>
            {# The post_summary is HTML, to show it as text only, pass it through the striptags filter #}
            {{ post.post_summary | striptags }}
        </article>
    {% endfor %}
{% endfor %}
```


## Get posts with a certain state (published, draft etc)

```twig
{# 
    Only return blog posts whos state is "PUBLISHED",
    valid states are: DRAFT, PUBLISHED, or SCHEDULED.
#}

{% set publishedBlogPosts = craft.hubspot.blogPosts("123123123", {
    state: "PUBLISHED",
}) %}

{% for post in publishedBlogPosts %}
    <article>
        <h5>
            <a href="{{ post.published_url }}">
                {{ post.html_title }}
            </a>
        </h5>
        {{ post.post_summary | striptags }}
    </article>
{% endfor %}
```

## Limit the number of results 

```twig 
{# Only return 7 posts #}
{% set blogPosts = craft.hubspot.blogPosts("123123123", {
    limit: 7,
}) %}

{% for post in blogPosts %}
    <article>
        <h5>
            <a href="{{ post.published_url }}">
                {{ post.html_title }}
            </a>
        </h5>
        {{ post.post_summary | striptags }}
    </article>
{% endfor %}
```

## Fetch blog posts matching search
The Hubspot API's search feature is kind of confusing, here is an example of the most common usage that you'll need, to learn more about searchable/queryable fields and which operators are supported, check the "Optional query string filters & options" section in [the API docs](https://developers.hubspot.com/docs/methods/blogv2/get_blog_posts)


```twig
{# Get the search term from the request #}
{% set searchTerm = craft.app.request.getParam("q", null) %}

{# 
    You can search any supported field, each field's supported operator 
    (icontains, exact, range etc) is appended to the field name, 
    so in this example we are searching all posts 
    where the name contains the searchTerm 
#}
{% set blogPosts = craft.hubspot.blogPosts(blogId, {
    state: "PUBLISHED",
    name__icontains: searchTerm
}) %}

{% for post in blogPosts %}
    <article>
        <h5>
            <a href="{{ post.published_url }}">
                {{ post.html_title }}
            </a>
        </h5>
        {{ post.post_summary | striptags }}
    </article>
{% endfor %}
```