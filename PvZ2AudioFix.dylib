#import <AVFoundation/AVFoundation.h>
#import <objc/runtime.h>

static IMP orig_setCategory;
static IMP orig_setCategoryOptions;
static IMP orig_setActive;

static BOOL fixed_setCategory(id self, SEL _cmd, AVAudioSessionCategory category, NSError **outError) {
    return ((BOOL(*)(id, SEL, AVAudioSessionCategory, NSError **))orig_setCategory)(self, _cmd, AVAudioSessionCategoryPlayback, outError);
}

static BOOL fixed_setCategoryOptions(id self, SEL _cmd, AVAudioSessionCategory category, AVAudioSessionCategoryOptions options, NSError **outError) {
    return ((BOOL(*)(id, SEL, AVAudioSessionCategory, AVAudioSessionCategoryOptions, NSError **))orig_setCategoryOptions)(self, _cmd, AVAudioSessionCategoryPlayback, AVAudioSessionCategoryOptionMixWithOthers, outError);
}

static BOOL fixed_setActive(id self, SEL _cmd, BOOL active, NSError **outError) {
    return ((BOOL(*)(id, SEL, BOOL, NSError **))orig_setActive)(self, _cmd, YES, outError);
}

__attribute__((constructor))
static void initAudioFix(void) {
    Class cls = [AVAudioSession class];
    Method m1 = class_getInstanceMethod(cls, @selector(setCategory:error:));
    Method m2 = class_getInstanceMethod(cls, @selector(setCategory:withOptions:error:));
    Method m3 = class_getInstanceMethod(cls, @selector(setActive:error:));

    if (m1) orig_setCategory = method_setImplementation(m1, (IMP)fixed_setCategory);
    if (m2) orig_setCategoryOptions = method_setImplementation(m2, (IMP)fixed_setCategoryOptions);
    if (m3) orig_setActive = method_setImplementation(m3, (IMP)fixed_setActive);

    [[AVAudioSession sharedInstance] setCategory:AVAudioSessionCategoryPlayback error:nil];
    [[AVAudioSession sharedInstance] setActive:YES error:nil];
}
