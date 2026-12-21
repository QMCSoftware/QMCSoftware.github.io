```{=html}
<%
const people = items.filter(person => person.group === templateParams.group);
if (people.length) {
%>
<ul>
<% for (const person of people) {
  const name = person.name || "@" + person.github[0];
  const profile = [person.homepage, person.linkedin, person.scholar].find(url => /^https?:\/\//i.test(url));
%>
<li>
  <% if (profile) { %><a href="<%- profile %>"><%- name %></a><% } else { %><%- name %><% } %>
  <% if (person.current_affiliation) { %>
  <span class="d-none d-sm-inline">—</span>
  <span class="d-block d-sm-inline text-secondary"><%- person.current_affiliation %></span>
  <% } %>
</li>
<% } %>
</ul>
<% } %>
```
