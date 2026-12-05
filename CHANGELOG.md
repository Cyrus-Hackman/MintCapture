# Changelog

## 1.0.0

- Add interactive portion screenshot selection (`Select Portion` / `Ctrl+Shift+A`) and configurable screenshot targets.
- Support output format hints in capture and improve recording state management.
- Improve region selection, Wayland screenshot handling, processing dialog cancellation, and annotation selection preservation.
- Improve recording library cache pruning and expand unit test coverage.

## 0.4.0

- Detect truncated final recording segments and quarantine corrupt trailing data without dropping timed-out segments.
- Improve mixed-DPI region coordinates and add X11 window-area picking.
- Add Library video trim, GIF export, and compression with asynchronous progress and cancellation.
- Add screenshot annotation with undo/redo, pixelation, and safe save-as behavior.
- Add desktop-portal screenshots on Wayland and document why Wayland recording remains deferred.

## 0.3.0

- Load Library thumbnails and video durations asynchronously, with cache reuse and pruning.
- Make interrupted-recording recovery safer by preserving uncertain segments and quarantining a corrupt trailing segment.
- Confirm moving captures to Trash, with a separate confirmation before permanent deletion.
- Refresh the cached Library listing when its folders change.
- Add rectangular region recording and screenshots, with pause/resume reusing the chosen area.
- Document screenshot targets, delay, clipboard, and recovery behavior.

## 0.2.0

- Add a PySide6 desktop interface with X11 screen recording and screenshot capture.
- Add FFmpeg format, quality, frame-rate, and audio settings.
- Add recording pause/resume segments, crash recovery, a system tray, and single-instance CLI controls.
- Add screenshot settings and a searchable local capture library.
