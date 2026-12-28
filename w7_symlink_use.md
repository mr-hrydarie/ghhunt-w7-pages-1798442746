---
layout: w7_symlink_layout
---
SYMLINK_LAYOUT_PAGE_BEGIN
DATA_NIL={% if site.data.w7_symlink_data %}NOT_NIL{% else %}NIL{% endif %}
INCLUDE_VARIABLE_BEGIN
{% assign f = "w7_root_target.txt" %}
{% include {{ f }} %}
INCLUDE_VARIABLE_END
SYMLINK_LAYOUT_PAGE_END
