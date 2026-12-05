include $(GNUSTEP_MAKEFILES)/common.make
GNUSTEP_INSTALLATION_DOMAIN = SYSTEM


APP_NAME = Stickies

Stickies_OBJC_FILES = \
	main.m \
	StickiesAppDelegate.m \
	StickyNoteController.m \
	StickyNoteWindow.m \
	StickyNoteView.m \
	StickyNoteDocument.m \
	StickyNoteDatabase.m \
	StickyNoteColors.m

Stickies_HEADER_FILES = \
	StickiesAppDelegate.h \
	StickyNoteController.h \
	StickyNoteWindow.h \
	StickyNoteView.h \
	StickyNoteDocument.h \
	StickyNoteDatabase.h \
	StickyNoteColors.h

Stickies_RESOURCE_FILES = \
	Stickies.png

# NextBSD ships libdispatch as /usr/lib/system/libsystem_dispatch
# (nextbsd/nextbsd#817); other systems keep -ldispatch.
ifeq ($(shell uname -s),NextBSD)
DISPATCH_LIBS = -L/usr/lib/system -lsystem_dispatch
else
DISPATCH_LIBS = -ldispatch
endif

ADDITIONAL_GUI_LIBS += $(DISPATCH_LIBS)

include $(GNUSTEP_MAKEFILES)/application.make

before-install::
	mkdir -p $(GNUSTEP_APPS)
