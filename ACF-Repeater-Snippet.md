```php
<?php if ($events_buttons_count) : ?>
	<ul class="box__buttons">
		<?php $i = 0; while ( $i < $events_buttons_count ) : ?>
			<?php
				$title = get_post_meta($post->ID, 'events_buttons_' . $i . '_title', true);
				$link = get_post_meta($post->ID, 'events_buttons_' . $i . '_link', true);
			?>
			<li>
				<a href="<?php echo $link; ?>" class="button-style button__has-arrow"><span><?php echo $title; ?></span></a>
			</li>
		<?php $i++; endwhile; ?>
	</ul>
<?php endif; ?>

```