{% set depth = 0 %}
{% set title_text = schema.keywords.get("title").literal | default("Schema Docs") %}
# {{ title_text }}
{# <span style='color:#cc6600'>**title_text = {{ title_text }}</span> #}
{% include "purl-intro.md" %}
{% set contentBase %}
{% with schema=schema, skip_headers=False, depth=depth %}
    {% include "content.md" %}
{% endwith %}
{% endset %}

{{ contentBase }}

----------------------------------------------------------------------------------------------------------------------------
{% if config.with_footer -%}
Generated using [json-schema-for-humans](https://github.com/coveooss/json-schema-for-humans){% if config.footer_show_time %} on {{ get_local_time() }}{% endif %}

{% endif -%}
