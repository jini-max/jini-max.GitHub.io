jini-max' first website
# My Projects
Here are a list of projects that I am have been working on:
# My Interests
I'm interested in teaching novice coders about computer science!
# My Blog
I'm really excited to blog my journey on GitHub.com.
# Get in Touch
<ul>
{% for post in site.posts %}
<li>
<a href="{{ post.url }}">{{ post.title }}</a>
</li>
{% endfor %}
</ul>
<!-- index.md 的 “My Blog” 小节里追加 -->
<ul>
{% for post in site.posts %}
  <li><a href="{{ post.url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>





<ul>
<li>
<a href="https://twitter.com/jini-max">Twitter</a>
</li>
<li>
<a href="https://github.com/jini-max">GitHub</a>
</li>
</ul>
