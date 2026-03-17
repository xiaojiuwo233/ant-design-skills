# Ant Design Component Semantic Descriptions

This document contains bundled offline semantic descriptions for Ant Design components. For per-component online semantic docs, see the Semantic sections in `llms.txt`.

> 70 components with semantic descriptions in this file (official library has 73 components total; not all have semantic docs)

## Usage

Each component's semantic description covers the elements in its DOM structure, their CSS class names, and style notes. Use this reference to:

1. **Understand component structure** — know the DOM hierarchy of a component
2. **Customize styles** — identify which class name to target for style overrides
3. **Debug issues** — quickly locate the element responsible for a style problem
4. **Theme customization** — understand which parts can be customized via Design Tokens

## Component List

### alert

- `root`: Root element. Contains the base styles for the alert box: border, background color, padding, border radius, and positioning.
- `section`: Content element. Uses flex layout to control content area arrangement and minimum width.
- `icon`: Icon element. Contains icon color, line height, margin, and support for different status icons.
- `title`: Title element. Contains text color and font styles for the title.
- `description`: Description element. Contains font size and line height for the description text.
- `actions`: Actions element. Contains layout and spacing for action buttons.
- `close`: Close button element. Contains base styles for the close button.

### anchor

- `root`: Root element. Contains positioning, padding, margin, and background color base styles.
- `item`: Link item element. Contains padding, text color, hover state, and transition animation.
- `itemTitle`: Title text element. Contains font styles, color transitions, text decoration, and transition effects.
- `indicator`: Indicator element. Contains width, height, background color, position change, and transition animation.

### autoComplete

- `root`: Root element. Contains relative positioning, inline-flex layout, cursor styles, transitions, border, and other base selector container styles.
- `prefix`: Prefix element. Contains layout and styling for prefix content.
- `input`: Input element. Contains search input styling, cursor control, font inheritance, and other search-related styles.
- `content`: Multiple selection container. Contains layout, spacing, and wrapping styles for selected items.
- `clear`: Clear button element. Contains layout, styling, and interactive effects for the clear button.
- `placeholder`: Placeholder element. Contains font styles and colors for placeholder text.
- `popup`:
  - `root`: Popup element. Contains popup layer positioning, z-index, background, border, box-shadow, and other popup container styles.
  - `list`: Popup list element. Contains option list layout, scrolling, max-height, and other list container styles.
  - `listItem`: Popup item element. Contains option item padding, hover effects, selected states, disabled states, and other option interactive styles.

### badge

- `root`: Root element. Contains relative positioning and inline-block layout to fit content width.
- `indicator`: Indicator element. Contains positioning, z-index, size, color, font, text alignment, background, border radius, shadow, and transition animation for the badge.

### breadcrumb

- `root`: Root element. Contains text color, font size, icon size, and an ordered list using flex layout.
- `item`: Item element. Contains text color, link color transitions, hover effect, padding, border radius, height, and margin.
- `separator`: Separator element. Contains margin and color styles for the separator.

### button

- `root`: Root element. Contains border styles, background color, padding, border radius, shadow, transition animation, cursor, font weight, alignment, and other complete button appearance styles.
- `content`: Content element. Wraps button text and controls no-wrap display, center alignment, and CJK character spacing optimization.
- `icon`: Icon element. Contains font size, color inheritance, and SVG style reset.

### calendar

- `root`: Root element. Contains background color, border, border radius, and overall layout structure.
- `header`: Header element. Controls layout and styles for the year selector, month selector, and mode switcher.
- `body`: Body element. Contains padding and layout for the calendar table, used to house the calendar grid.
- `content`: Content element. Controls width, height, and table styles for the calendar table.
- `item`: Item element. Contains background color, border, hover state, and selected state interaction styles for calendar cells.

### card

- `root`: Card root element. Contains positioning, background color, border, border radius, shadow, padding, and other container base styles.
- `header`: Card header area. Contains flex layout, min-height, padding, text color, font weight, font size, background color, bottom border, and top border radius.
- `body`: Card content area. Contains padding and font size for content display.
- `extra`: Top-right action area. Contains text color and layout styles for extra content.
- `title`: Card title. Contains inline-block layout, flex proportion, and text ellipsis styles.
- `actions`: Card bottom action group. Contains flex layout, list style reset, background color, top border, and bottom border radius.
- `cover`: Title cover. Contains display and layout styles for the cover image.

### card:meta

- `root`: Meta root element.
- `section`: Meta content element.
- `avatar`: Meta avatar.
- `title`: Meta title.
- `description`: Meta description.

### cascader

- `root`: Root element. Contains relative positioning, inline-flex layout, cursor styles, transitions, border, and other base selector container styles.
- `prefix`: Prefix element. Contains layout and styling for prefix content.
- `suffix`: Suffix element. Contains layout and styling for suffix content such as the clear button and arrow icon.
- `input`: Input element. Contains search input styling, cursor control, font inheritance, and other search-related styles.
- `content`: Multiple selection container. Contains layout, spacing, and wrapping styles for selected items.
- `clear`: Clear button element. Contains layout, styling, and interactive effects for the clear button.
- `item`: Multiple selection item element. Contains border, background, padding, and margin styles.
- `itemContent`: Multiple selection item content area. Contains text ellipsis styles.
- `itemRemove`: Multiple selection item remove button. Contains font-related styles.
- `placeholder`: Placeholder element. Contains font styles and colors for placeholder text.
- `popup`:
  - `root`: Popup element. Contains popup layer positioning, z-index, background, border, box-shadow, and other popup container styles.
  - `list`: Popup list element. Contains option list layout, scrolling, max-height, and other list container styles.
  - `listItem`: Popup item element. Contains option item padding, hover effects, selected states, disabled states, and other option interactive styles.

### checkbox

- `root`: Root element. Contains inline flex layout, baseline alignment, cursor style, and reset styles for the checkbox container.
- `icon`: Checkbox element. Contains size, direction, background color, border, border radius, transition animation, and checkmark styles for the checked state.
- `label`: Label element. Contains padding and spacing between text and the checkbox.

### collapse

- `root`: Root element. Contains border, border radius, background color, and other container styles controlling overall layout and appearance of the collapse panel.
- `header`: Header element. Contains flex layout, padding, color, line height, cursor, transition animation, and other interaction and style properties for the panel header.
- `title`: Title element. Contains flex adaptive layout and right margin for the title text.
- `body`: Content element. Contains padding, color, and background color for the panel content area.
- `icon`: Icon element. Contains font size, transition animation, and rotation transform for the expand/collapse arrow.

### colorPicker

- `root`: Trigger container. Contains border styles, transition animation, and size control, showing a color swatch and text content.
- `popup`:
  - `root`: Popup panel root container. Contains background color, shadow, color picker panel, slider controls, and preset color styles.

### datePicker

- `root`: Root element. Contains relative positioning, inline flex layout, padding, border radius, and transition animation for the date picker container.
- `prefix`: Prefix element. Contains flex layout and right margin for prefix content.
- `input`: Input element. Contains relative positioning, width, color, font, line height, and transition animation for core input interaction styles.
- `suffix`: Suffix element. Contains flex layout, color, line height, pointer events, and transition animation.
- `popup`:
  - `container`: Container element. Sets background color, padding, border radius, shadow, border, and content display styles.
  - `header`: Popup header element. Contains layout and styles for navigation buttons, month/year selectors, and other header controls.
  - `body`: Popup body element. Contains container layout and styles for the date panel table.
  - `content`: Popup content element. Contains width, border, cell, and other content display styles for the date table.
  - `item`: Popup item element. Contains size, background color, border radius, hover state, and selected state interaction styles for date cells.
  - `footer`: Popup footer element. Contains layout styles for confirm/cancel buttons and quick selection in the bottom action area.

### descriptions

- `root`: Root element. Contains base styles, reset styles, border styles, and layout direction for the description list container.
- `header`: Header element. Contains flex layout, alignment, and bottom margin for the header area.
- `title`: Title element. Contains text ellipsis, flex proportion, color, font weight, font size, and line height.
- `extra`: Extra content element. Contains left margin, color, and font size for the extra action area.
- `label`: Label element. Contains color, font weight, font size, line height, text alignment, and colon styles.
- `content`: Content element. Contains table cell layout, color, font size, line height, and text wrapping for content display.

### divider

- `root`: Root element. Contains border-top styles and base container styles for the divider.
- `content`: Content element. Contains inline-block display and padding for divider text content.
- `rail`: Rail element. Contains border-top styles for the divider connecting rail.

### drawer

- `root`: Root element. Contains fixed positioning, z-index, pointer events, and color base styles for the drawer container.
- `mask`: Mask element. Contains absolute positioning, z-index, background color, and pointer events for the mask layer.
- `section`: Drawer container element. Contains flex layout, width/height, overflow, background color, and pointer events for the drawer body.
- `header`: Header element. Contains flex layout, alignment, padding, font size, line height, and bottom border for the header area.
- `body`: Content element. Contains flex proportion, min size, padding, and overflow scroll for the content area.
- `footer`: Footer element. Contains flex shrink, padding, and top border for the bottom action area.
- `title`: Title element. Contains flex proportion, margin, font weight, font size, and line height.
- `extra`: Extra element. Contains fixed flex layout styles for extra action content.
- `dragger`: Drag handle element. Used to resize the drawer. Contains absolute positioning, transparent background, pointer events, hover state, and drag state styles.
- `close`: Close button element. Contains base styles for the close button.

### dropdown

- `root`: Dropdown root element. Sets positioning, z-index, and container styles.
- `itemTitle`: Dropdown item title content area. Sets layout and text styles.
- `item`: Single dropdown item element. Sets item interaction states and background styles.
- `itemContent`: Dropdown item main content area. Sets content layout and link styles.
- `itemIcon`: Dropdown item icon area. Sets icon size and spacing styles.

### empty

- `root`: Root element. Sets text alignment, font, and line height styles.
- `image`: Image element. Sets height, opacity, margin, and image styles.
- `description`: Description element. Sets text color styles.
- `footer`: Footer element. Sets top margin and action button styles.

### floatButton

- `root`: Root element. Sets base styles, shape/size, type theme, fixed positioning, z-index, shadow, and spacing for the float button container.
- `content`: Content element. Sets font size, color, alignment, and text wrapping for button text content.
- `icon`: Icon element. Sets size, color, line height, and alignment for the button icon.

### floatButtonGroup

- `root`: Root element. Sets container styles, fixed positioning, z-index, padding, spacing, and direction mode for the float button group.
- `list`: List element. Sets flex layout, border radius, shadow, transition animation, and vertical alignment for the button group list container.
- `item`: List item element. Sets styles, size, shape, type, state, icon, and content for individual float buttons.
- `itemIcon`: List item icon element. Sets size, color, and alignment for the float button icon.
- `itemContent`: List item content element. Sets styles for the float button content area including text, badge, and description.
- `trigger`: Trigger element. Sets trigger button styles, shape, icon, hover state, and expand/collapse interaction in menu mode.
- `triggerIcon`: Trigger icon element. Sets trigger button icon styles, rotation animation, and toggle state.
- `triggerContent`: Trigger content element. Sets content area styles for the trigger button including text, badge, and status indicator.

### form

- `root`: Root element. Contains bottom margin, vertical alignment, transition animation, hidden state, error/warning state, and other base styles for form item containers.
- `label`: Label element. Contains flex layout, overflow hidden, no-wrap, text alignment, vertical alignment, label color, font size, height, required mark, and other label display styles.
- `content`: Content element. Contains layout, styles, and related styles for the form content area and control container.

### image

- `root`: Root element. Sets relative positioning and inline-block layout.
- `image`: Image element. Sets width, height, and vertical alignment.
- `cover`: Hover overlay element. Sets absolute positioning, background color, opacity, and transition animation.
- `popup`:
  - `root`: Preview root element. Sets fixed positioning, z-index, and background mask styles.
  - `mask`: Preview mask element. Sets absolute positioning and semi-transparent background.
  - `body`: Preview content element. Sets flex layout, center alignment, and pointer events.
  - `footer`: Preview footer element. Sets absolute positioning, centered layout, and bottom action area styles.
  - `actions`: Preview actions element. Sets flex layout, background color, border radius, and action button styles.

### input

- `root`: Root element. Contains relative positioning, inline-block layout, width, min-width, padding, color, font, line height, border radius, transition animation, and other base styles for the input container.
- `input`: Input element. Contains core interaction styles and text input related styles.
- `prefix`: Prefix wrapper element. Contains layout and styles for prefix content.
- `suffix`: Suffix wrapper element. Contains layout and styles for suffix content.
- `count`: Character count element. Contains font and color styles for character count display.

### input:password

- `root`: Root element.
- `input`: Input element.
- `prefix`: Prefix wrapper element.
- `suffix`: Suffix wrapper element.
- `count`: Character count element.

### inputNumber

- `root`: Root element. Sets inline-block layout, width, border radius, and reset styles.
- `input`: Input element. Sets font, line height, text input, and interaction styles.
- `prefix`: Prefix wrapper element. Sets flex layout, alignment, and right margin.
- `suffix`: Suffix wrapper element. Sets flex layout, margin, and transition animation.
- `action`: Single action button element. Sets button styles, hover effect, and click interaction.
- `actions`: Actions element. Sets absolute positioning, width, flex layout, and numeric step button styles.

### inputSearch

- `root`: Root element.
- `input`: Input element.
- `prefix`: Prefix wrapper element.
- `suffix`: Suffix wrapper element.
- `count`: Character count element.
- `button`:
  - `root`: Button root element.
  - `icon`: Button icon element.
  - `content`: Button content element.

### list

- `extra`: Extra content.
- `actions`: List action group.

### masonry

- `root`: Root element. Sets relative positioning, flex layout, and masonry container styles.
- `item`: Item element. Sets absolute positioning, width calculation, transition animation, and masonry item styles.

### mentions

- `root`: Root element. Sets inline flex layout, relative positioning, padding, and border styles.
- `textarea`: Textarea element. Sets font, line height, text input, and background styles.
- `popup`: Popup element. Sets absolute positioning, z-index, background color, border radius, shadow, and dropdown option styles.
- `suffix`: Suffix element. Contains layout and styles for suffix content such as the clear button.

### menu

- `root`: Root element. Contains base styles and layout for the menu container.
- `item`: Item element. Contains relative positioning, block display, margin, white-space handling, cursor, transition animation, and other base interaction styles for menu items.
- `itemContent`: Item content element. Contains layout and typography styles for menu item content.
- `itemIcon`: Icon element. Contains min-width, font size, transition animation, icon reset styles, and spacing from text.
- `itemTitle`: Menu title element (not effective in horizontal mode). Contains title text styles and layout.
- `list`: Menu list element (not effective in horizontal mode). Contains layout and container styles for the menu list.
- `popup`: Popup menu (not effective in inline mode). Contains positioning, z-index, and background styles for the popup layer.
- `subMenu`:
  - `itemTitle`: Submenu title element. Contains submenu title styles and interaction effects.
  - `list`: Submenu list element. Contains layout and container styles for the submenu list.
  - `item`: Submenu item element. Contains styles and interaction effects for submenu items.
  - `itemIcon`: Submenu item icon element. Contains size and styles for submenu icons.
  - `itemContent`: Submenu item content element. Contains layout and typography for submenu content.

### message

- `root`: Root element. Sets fixed positioning, z-index, padding, background color, border radius, shadow, and animation styles.
- `icon`: Icon element. Sets font size, right margin, and status color styles.
- `content`: Content element. Sets inline-block layout, text color, and content display styles.

### modal

- `root`: Root element. Contains relative positioning, top position, width, max-width, margin, and bottom padding base layout styles for the modal container.
- `mask`: Mask element. Contains fixed positioning, z-index, background color, and transition animation for the mask layer.
- `wrapper`: Wrapper element. Generally used as an animation container with animation and transition styles.
- `container`: Modal container element. Contains relative positioning, background color, background clip, border, border radius, shadow, pointer events, and padding for the modal body.
- `header`: Header element. Contains header padding and bottom border styles.
- `title`: Title element. Contains margin, color, font weight, font size, line height, and text wrapping.
- `body`: Content element. Contains background color and padding for the content area.
- `footer`: Footer element. Contains background color, padding, top border, and border radius for the footer area.

### notification

- `root`: Root element. Sets fixed positioning, z-index, padding, background color, border radius, shadow, and animation styles.
- `icon`: Icon element. Sets absolute positioning, font size, line height, and status color styles.
- `title`: Title element. Sets color, font size, line height, and margin styles.
- `description`: Description element. Sets font size, color, and margin styles.
- `actions`: Actions element. Sets float right, top margin, and action button layout styles.

### otp

- `root`: Root element. Sets inline flex layout, alignment, column gap, and wrapper styles.
- `input`: Input element. Sets text center, padding, and numeric input styles.
- `separator`: Separator element. Sets display styles for separators between OTP input boxes.

### pagination

- `root`: Root element. Sets flex layout, alignment, wrapping, and list styles.
- `item`: Page item element. Sets size, padding, border, background color, hover state, and active state styles.

### popconfirm

- `root`: Root element. Sets absolute positioning, z-index, transform origin, arrow direction, and popup container styles.
- `container`: Container element. Sets background color, padding, border radius, shadow, border, and content display styles.
- `arrow`: Arrow element. Sets width, height, position, color, and border styles.
- `title`: Title element. Sets title text styles and spacing.
- `content`: Description element. Sets description text styles and layout.

### popover

- `root`: Root element. Sets absolute positioning, z-index, transform origin, arrow direction, and popup container styles.
- `container`: Container element. Sets background color, padding, border radius, shadow, border, and content display styles.
- `arrow`: Arrow element. Sets width, height, position, color, and border styles.
- `title`: Title element. Sets title text styles and spacing.
- `content`: Content element. Sets content text styles and layout.

### progress

- `root`: Root element. Sets relative positioning and base container styles.
- `body`: Body element. Sets layout and size styles for the progress bar.
- `rail`: Rail element. Sets background track color and border radius; not present in steps mode.
- `track`: Track element. Sets fill color and transition animation for the progress fill.
- `indicator`: Indicator element. Sets position and font styles for percentage text or icon.

### qrCode

- `root`: Root element. Sets flex layout, padding, background color, border, border radius, and relative positioning.
- `cover`: Cover element. Sets absolute positioning, z-index, background color, and loading state overlay styles.

### radio

- `root`: Root element. Contains layout styles, cursor style, and disabled state text color for the base container.
- `icon`: Radio button element. Contains border radius, transition animation, border styles, hover state, and focus state interaction styles.
- `label`: Label element. Contains padding, text color, disabled state, and alignment styles.

### result

- `root`: Root element. Contains text alignment and layout styles for the base container.
- `title`: Title element. Contains font size, text color, line height, and alignment.
- `subTitle`: Subtitle element. Contains font size, text color, and line height.
- `body`: Content element. Contains margin, padding, and background color for the content area.
- `extra`: Action area element. Contains margin, text alignment, and internal element spacing.
- `icon`: Icon element. Contains margin, text alignment, font size, and status color styles.

### ribbon

- `root`: Root element. Sets relative positioning and wrapper container styles.
- `indicator`: Indicator element. Sets absolute positioning, padding, background color, border radius, and ribbon styles.
- `content`: Text element. Sets text color and ribbon content display styles.

### segmented

- `root`: Root element. Sets inline-block layout, padding, background color, border radius, transition animation, and container styles.
- `item`: Option element. Sets relative positioning, text alignment, cursor, transition animation, selected background color, and hover state styles.
- `icon`: Icon element. Sets icon size, color, and spacing from text.
- `label`: Label content element. Sets min-height, line height, padding, text ellipsis, and content layout styles.

### select

- `root`: Root element. Contains relative positioning, inline-flex layout, cursor styles, transitions, border, and other base selector container styles.
- `prefix`: Prefix element. Contains layout and styling for prefix content.
- `suffix`: Suffix element. Contains layout and styling for suffix content such as the clear button and arrow icon.
- `input`: Input element. Contains search input styling, cursor control, font inheritance, and other search-related styles.
- `content`: Content element. Contains layout, spacing, and wrapping styles for selected items.
- `clear`: Clear button element. Contains layout, styling, and interactive effects for the clear button.
- `item`: Multiple selection item element. Contains border, background, padding, and margin styles.
- `itemContent`: Multiple selection item content area. Contains text ellipsis styles.
- `itemRemove`: Multiple selection item remove button. Contains font-related styles.
- `placeholder`: Placeholder element. Contains font styles and colors for placeholder text.
- `popup`:
  - `root`: Popup element. Contains popup layer positioning, z-index, background, border, box-shadow, and other popup container styles.
  - `list`: Popup list element. Contains option list layout, scrolling, max-height, and other list container styles.
  - `listItem`: Popup item element. Contains option item padding, hover effects, selected states, disabled states, and other option interactive styles.

### skeleton

- `root`: Root element. Contains table display, width, animation, border radius, and other base styles for the skeleton container.
- `header`: Header element. Contains table cell, padding, and vertical alignment for the avatar placeholder area.
- `section`: Section element. Contains layout styles for the skeleton content area.
- `avatar`: Avatar element. Contains inline-block display, vertical alignment, background color, size, and border radius for the avatar placeholder.
- `title`: Title element. Contains width, height, background color, and border radius for the title placeholder.
- `paragraph`: Paragraph element. Contains padding, list item styles, background color, and border radius for the paragraph placeholder.

### skeleton:element

- `root`: Root element.
- `content`: Content element.

### slider

- `root`: Root element. Sets relative positioning, height, margin, padding, cursor, and touch event control.
- `track`: Track selection element. Sets absolute positioning, background color, border radius, and transition animation.
- `tracks`: Multi-segment track container element. Sets absolute positioning and transition animation.
- `rail`: Background rail element. Sets absolute positioning, background color, border radius, and transition animation.
- `handle`: Slider handle element. Sets absolute positioning, size, outline, user selection, background color, border shadow, border radius, cursor, and transition animation.

### space

- `root`: Root element. Contains flex layout, gap, alignment, wrapping, and other base styles for the space container.
- `item`: Wrapped child component. Contains layout and styles for space items, providing a wrapper for inline alignment of each child.
- `separator`: Separator. Contains styles for the separator element.

### spin

- `root`: Root element. Sets absolute positioning, display control, color, font size, text alignment, vertical alignment, opacity, and transition animation (only effective when `fullscreen` is false).
- `indicator`: Indicator element. Sets width, height, font size, inline-block display, transition animation, transform origin, line height, and color.

### spin:fullscreen

- `mask`: Mask element.
- `indicator`: Indicator element.

### splitter

- `root`: Root element. Sets flex layout, width/height, alignment, and stretch styles.
- `panel`: Panel element. Sets flex basis, growth ratio, and panel container styles.
- `dragger`: Drag control element. Sets absolute positioning, user selection, z-index, center alignment, background color, hover state, and active state styles.

### statistic

- `root`: Root element. Contains reset styles and overall container styles for the statistic component.
- `header`: Header element. Contains bottom padding and layout styles for the header area.
- `title`: Title element. Contains text color and font size for the title text.
- `content`: Content element. Contains text color, font size, and font family for the value display.
- `prefix`: Prefix element. Contains inline-block display and right margin for prefix content.
- `suffix`: Suffix element. Contains inline-block display and left margin for suffix content.

### steps

- `root`: Root element. Contains flex layout, no-wrap, alignment, CSS variables, and other base styles for the steps container.
- `item`: Step item element. Contains flex layout and relative positioning for individual step item base container.
- `itemWrapper`: Step item inner wrapper element. Contains flex layout, no-wrap, and top padding for step item content.
- `itemIcon`: Step item icon element. Contains icon size, positioning, and font size.
- `itemHeader`: Step item header element. Contains flex layout, no-wrap, and alignment for the header area.
- `itemTitle`: Step item title element. Contains color, font size, line height, text wrapping, and transition animation.
- `itemSubtitle`: Step item subtitle element. Contains color, font weight, font size, line height, margin, and text wrapping.
- `itemSection`: Step item section element. Contains layout and styles for the step item content area.
- `itemContent`: Step item content element. Contains color, font size, line height, text wrapping, and transition animation.
- `itemRail`: Step item connector element. Contains border styles, border width, and transition animation for the connecting line.

### steps:items

- `root`: Root element.
- `wrapper`: Step item inner wrapper element.
- `icon`: Step item icon element.
- `header`: Step item header element.
- `title`: Step item title element.
- `subtitle`: Step item subtitle element.
- `section`: Step item section element.
- `content`: Step item content element.
- `rail`: Step item connector element.

### switch

- `root`: Root element. Contains min-width, height, line height, vertical alignment, background color, border, border radius, cursor, transition animation, user selection, and other base styles for the switch container.
- `content`: Content element. Contains block display, overflow hidden, border radius, height, padding, and transition animation for the switch content area.

### table

- `root`: Root element. Contains font size, background color, border radius, and scrollbar color for the table container.
- `section`: Container element. Contains clearfix, max-width, and scrollbar background for the table wrapper.
- `header`:
  - `wrapper`: Header container element. Contains layout and container styles for the table header.
  - `row`: Header row element. Contains layout and styles for header rows.
  - `cell`: Header cell element. Contains relative positioning, padding, text wrapping, background color, text color, and font weight for header cells.
- `title`: Title element. Contains styles and layout for the table title.
- `body`:
  - `wrapper`: Body container element. Contains layout and container styles for the table body.
  - `row`: Body row element. Contains hover effect, selected state, and expanded state interaction styles for data rows.
  - `cell`: Body cell element. Contains relative positioning, padding, and text wrapping base styles for data cells.
- `footer`: Footer element. Contains background color and text color styles for the table footer.
- `content`: Content element. Contains styles and layout for the table content area.
- `pagination`:
  - `root`: Pagination root element. Contains base styles and layout for the pagination component.
  - `item`: Pagination item element. Contains styles and interaction effects for pagination items.

### tabs

- `root`: Root element. Contains base styles, layout, and direction control for the tab container.
- `item`: Item element. Contains relative positioning, padding, color, text ellipsis, border radius, transition animation, and other tab item styles and interaction effects.
- `header`: Header element. Contains layout, background, and border styles for the tab header navigation.
- `indicator`: Indicator element. Contains color, position, size, and transition animation for the active state indicator bar.
- `content`: Content element. Contains layout and padding for the tab content panel.
- `popup`:
  - `root`: Popup menu element. Contains absolute positioning, z-index, display control, max-height, and scroll styles for the dropdown menu.

### tag

- `root`: Root element. Contains inline-block layout, auto height, padding, font size, line height, no-wrap, background color, border, border radius, opacity, transition animation, text alignment, relative positioning, and other base styles for the tag.
- `icon`: Icon element. Contains font size, color, cursor, and transition animation for icon display.
- `content`: Content element. Contains color and font styles for the text content area.

### tag:group

- `root`: Root element. Sets container styles and layout for the tag group.
- `item`: Tag item element. Sets inline-block display, height, padding, font size, line height, background color, border, border radius, opacity, transition animation, and selectable state styles.

### textArea

- `root`: Root element. Sets styles, border, border radius, transition animation, and state control for the textarea wrapper.
- `textarea`: Textarea element. Sets font, line height, padding, color, background, border, text input, and multi-line text display styles.
- `count`: Character count element. Sets position, font, color, and value statistics styles for the character count display.

### timePicker

- `root`: Root element. Contains relative positioning, inline-flex layout, padding, border radius, and transition animation for the time picker container.
- `prefix`: Prefix element. Contains flex layout and margin styles for prefix content.
- `input`: Input element. Contains relative positioning, width, color, font, line height, and interactive transition effects.
- `suffix`: Suffix element. Contains flex layout, color, line height, pointer events, and transition styles.
- `popup`:
  - `container`: Panel container element. Sets background color, padding, border radius, shadow, border, and content display styles.
  - `content`: Content element. Contains the time table with width, border, and cell styling.
  - `item`: Time cell element. Contains size, background, border radius, hover state, and selected state styling.
  - `footer`: Footer element. Contains confirm/cancel buttons and shortcut selection with layout styles.

### timeline

- `root`: Root element. Sets list style reset, vertical layout, dot icons, outline styles, alternating layout, and other base container styles for the timeline.
- `item`: Node element. Sets relative positioning, margin, padding, font size, completion state, color theme, and layout direction base styles for individual time nodes.
- `itemWrapper`: Node wrapper element. Sets wrapper container styles for time node content.
- `itemIcon`: Node icon element. Sets absolute positioning, size, background color, border, border radius, and ripple animation for the node head icon.
- `itemHeader`: Node header element. Sets layout, alignment, and text direction for the header area containing title and connector line.
- `itemTitle`: Node title element. Sets font size, line height, and color for node title text.
- `itemSection`: Node section element. Sets flex layout, wrapping, and spacing for the section container including header and content.
- `itemContent`: Node content element. Sets relative positioning, top offset, left margin, text color, and word-wrapping for node detail content.
- `itemRail`: Node connector element. Sets absolute positioning, top offset, left offset, height, border color, width, and style for the line connecting time nodes.

### timeline:items

- `root`: Root element.
- `wrapper`: Node inner wrapper element.
- `icon`: Node icon element.
- `header`: Node header element.
- `title`: Node title element.
- `section`: Node section element.
- `content`: Node content element.
- `rail`: Node connector element.

### tooltip

- `root`: Root element (contains arrow and content elements). Sets absolute positioning, z-index, block display, max-width, visibility, transform origin, and arrow background color.
- `container`: Content element. Sets min-width/height, padding, color, text alignment, background color, border radius, shadow, and border styles.
- `arrow`: Arrow element. Sets width, height, position, color, and border styles.

### tour

- `root`: Tour root container. Sets absolute positioning, z-index, max-width, visibility, arrow background color variable, and theme styles.
- `cover`: Card cover area. Sets text center alignment, padding, and image width for image display.
- `section`: Card main content area. Sets text alignment, border radius, box shadow, relative positioning, background color, border, and background clip for card styles.
- `footer`: Card footer action area. Sets padding, text right alignment, border radius, and flex layout for the footer container.
- `actions`: Action button group container. Sets left auto margin and button spacing for button group layout.
- `indicator`: Single indicator element. Sets width/height, inline-block display, border radius, background color, right margin, and active state for dot styles.
- `indicators`: Indicator group container. Sets inline-block display for the indicator container.
- `header`: Card header area. Sets padding, width calculation, and word-wrapping for the header container.
- `title`: Tour title text. Sets font weight for the title text.
- `description`: Tour description text. Sets padding and word-wrapping for description text.
- `mask`: Mask element. Sets fixed positioning, full-screen coverage, z-index, pointer events, and transition animation for the mask.

### transfer

- `root`: Root element. Sets flex layout and base styles for the transfer container.
- `section`: Section element. Sets flex layout, width, height, min-height, border, and border radius for the individual transfer list container.
- `header`: Header element. Sets flex layout, alignment, height, padding, color, background color, bottom border, and border radius for the header area.
- `title`: Title element. Sets text ellipsis, flex proportion, text alignment, and left auto margin for title text layout.
- `body`: Content element. Sets container styles and layout control for the list body area.
- `list`: List element. Sets styles, layout, and scroll control for list content.
- `item`: List item element. Sets relative positioning, padding, border, hover state, selected state, and disabled state interaction styles.
- `itemIcon`: List item icon element. Sets checkbox and other icon styles and interaction states.
- `itemContent`: List item content element. Sets text ellipsis and padding for list item text display.
- `footer`: Footer element. Sets styles and layout for the bottom action area.
- `actions`: Actions element. Sets styles, layout, and interaction states for the transfer button group.

### tree

- `root`: Root element. Sets base styles, layout, and container control for the tree component.
- `item`: Item element. Sets base styles, drag state, role attributes, indent, switcher, and content wrapper structure for tree nodes.
- `itemTitle`: Title element. Sets display styles and text content for tree node title text.
- `itemIcon`: Icon element. Sets styles, size, and state display for tree node icons.

### treeSelect

- `root`: Root element. Contains tree selector base styles, border, and border radius container styles.
- `prefix`: Prefix element. Contains layout and styles for prefix content.
- `input`: Input element. Contains text input, search, selected value display, and other core input interaction styles.
- `suffix`: Suffix element. Contains suffix content, clear button, dropdown arrow, and other suffix area styles.
- `content`: Multiple selection container. Contains layout, spacing, and wrapping styles for selected items.
- `item`: Multiple selection item element. Contains border, background, padding, and margin styles.
- `itemContent`: Multiple selection item content area. Contains text ellipsis styles.
- `itemRemove`: Multiple selection item remove button. Contains font-related styles.
- `placeholder`: Placeholder element. Contains font styles and colors for placeholder text.
- `popup`:
  - `root`: Popup element. Contains dropdown tree selection panel positioning, z-index, background, border, shadow, and other popup layer styles.
  - `item`: Popup item element. Contains tree node option styles, hover state, selected state, and other interaction states.
  - `itemTitle`: Popup title element. Contains tree node title text display styles.

### upload

- `root`: Root container element. Contains layout styles, disabled state text color, user selection control, and cursor base styles.
- `list`: File list container. Contains layout arrangement, transition animation, and spacing control styles.
- `item`: File item element. Contains padding, background color, border styles, hover effect, status colors, and transition animation.
