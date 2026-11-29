=== Admin Bar Login ===
Contributors: scribu, appthemes, m_uysl
Tags: login, admin bar, toolbar, frontend login
Requires at least: 5.8
Tested up to: 7.2
Requires PHP: 7.2
Stable tag: 1.1.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Show a compact login experience in the admin bar for logged-out visitors.

== Description ==

By default, when a visitor accesses your site, the admin bar is not shown. This makes sense for a blog, where you’re the only one that has an account.

However, if you're running a site where most visitors need to be logged in before doing anything useful, you probably want to make it as easy as possible for them to log in or register.

This is what this plugin is for: it shows the login form right there in the admin bar, so that users don’t need to load another page just to enter their username and password.

== Screenshots ==

1. Admin Login Form in action.

== Changelog ==

= 1.1.2 =
* fixed encoded query values (e.g. search terms containing "&") being broken in the post-login redirect
* tested up to WordPress 7.2

= 1.1.1 =
* load blueprint without logged-in user
* cleaned up plugin header metadata

= 1.1.0 =
* modernized the frontend toolbar integration for current WordPress versions
* replaced the legacy toolbar output with an accessible inline desktop login form
* improved redirect handling and language-direction-aware toolbar placement
* refreshed plugin metadata and compatibility information
* added blueprint
* tested up to WordPress 7.0

= 1.0.2 =
* css improvements

= 1.0.1 =
* show Register link only when registration is enabled
* small css changes

= 1.0 =
* initial release
