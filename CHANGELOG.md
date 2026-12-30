# Media Module

## v13.0.1 (unreleased)
 * Czech wording: "Upravit" instead of "Editovat"

## v13.0 (2026-12-06)
 * JabiruCMS 13: Laravel 13 and PHP 8.5

## v9.0 (2024-11-16)
 * JabiruCMS on Laravel 9
 * improved media selector; a default background colour for generated images in the config

## AsgardCMS, not released
 * [ADDED] Laravel 5.6 compatibility

## v3.6.0
 * [ADDED] New MediaMuliple component for vuejs projects

## v3.5.1
 * [CHANGED] Modify media controller to use Imagy non-statically

## v3.5.0
 * [CHANGED] Let File implement the <code>Responsable</code> interface which allows it being returned from a controller directly.

## v3.4.0
 * [CHANGED] Fixed vuejs compatibility

## v3.1.0
 * [ADDED] Creating an UploadZone component
 * [ADDED] Creating the media list component for media modal
 * [ADDED] Creating a single media vue component
 * [ADDED] New media permissions for folders
 * [ADDED] Creating NewFolder component
 * [ADDED] Creating UploadButton component
 * [ADDED] Ability to arrange Media in folders
 * [ADDED] Ability to move files inside folders
 * [ADDED] Ability to move folders inside folders
 * [CHANGED] Allow pdfs to be uploaded by default too
 * [CHANGED] Fixed SingleMedia component to correctly unset a selected media

## v3.0.0
 * [ADDED] New <code>MaxFolderSizeRule</code> class, using new validator classes in laravel 5.5
 * [CHANGED] Using return type hints in <code>MediaController</code>
 * [CHANGED] Optional media fields are set to allow null
 * [CHANGED] The media menu item weight has been changed to <code>20</code>.

## v2.5.0
 * [ADDED] <code>FileWasCreated</code> event
 * [ADDED] <code>FileWasUpdated</code> event
 * [ADDED] <code>FileIsCreating</code> hookable event
 * [ADDED] <code>FileIsUpdating</code> hookable event
 * [ADDED] New Sidebar event handler class replacing the old <code>SidebarExtender</code> class
 * [CHANGED] Using the @push js stacks over the scripts section
 * [CHANGED] Using the @push css stacks over the styles section

## v2.4.0
 * [ADDED] new blade directive for thumbnails <code>@thumbnail('path', 'thumbnailName')</code>
 * [CHANGED] Ability to set the field name for media directives (single & multiple), as forth argument
 * [CHANGED] Fixing URL generation in case of S3, remove first <code>/</code>

## v2.0.0
 * [ADDED] Laravel 5.4 compatibility
 * [ADDED] New way to define thumbnails, no more via a config file but via a class.
 * [ADDED] Adding a new resize canvas image manipulation
 * [CHANGED] Using new more flexible way of handle permissions via middleware
 * [CHANGED] Protecting api routes with api admin middleware
 * [CHANGED] Allow usage of multiple media partials on create views
 * [CHANGED] Cleaned up file partials, both create and edit views use the event system
 * [CHANGED] Allow <code>Imagy->getThumbnail()</code> to get the File entity directly
 * [DELETED] Removing laracasts/flash dependency
