This line should be added before closing the head tag

theme.liquid
`
{% if request.page_type == 'product' %}
  	<script src="https://code.jquery.com/jquery-1.9.1.min.js"></script>
  	<script charset="utf-8" src="https://ucarecdn.com/libs/widget/3.x/uploadcare.full.min.js"></script>
  	<script src="{{ 'uploadcare.js' | asset_url }}" defer="defer"></script>
  	{{ 'uploadcare.scss.css' | asset_url | stylesheet_tag }}
  {% endif %}
`