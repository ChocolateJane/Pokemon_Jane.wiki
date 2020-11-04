Credit to DizzyEgg for this feature. This feature may also be directly pulled from DizzyEgg's nature_color branch.

This tutorial will color a stat's number based on whether the stat is boosted or reduced by the Pokemon's nature. This tutorial will use red for boost and blue for reduction, to match the vanilla games. Keep in mind that Egg's repo uses light red for reduction, instead.

This tutorial will color a stat's number based on whether the stat is boosted or reduced by the Pokemon's nature. This tutorial will use red for boost and blue for reduction, to match the vanilla games. Keep in mind that Egg's repo uses light red for reduction, instead.

[DATA HK](https://sites.google.com/site/datahk2020hariini/)

We will write a new function that accepts the nature modification as a parameter and colors the stats accordingly. Add this function:

//...
  static void SetMainMoveSelectorColor(u8 whichColor);
  static void KeepMoveSelectorVisible(u8 firstSpriteId);
+ static void BufferStat(u8 *dst, s8 natureMod, u32 stat, u32 strId, u32 n);

  // const rom data
  #include "data/text/move_descriptions.h"
  #include "data/text/nature_names.h"
//...
static void BufferStat(u8 *dst, s8 natureMod, u32 stat, u32 strId, u32 n)
{
    static const u8 sTextNatureDown[] = _("{COLOR}{08}");
    static const u8 sTextNatureUp[] = _("{COLOR}{05}");
    static const u8 sTextNatureNeutral[] = _("{COLOR}{01}");
    u8 *txtPtr;

    if (natureMod == 0)
        txtPtr = StringCopy(dst, sTextNatureNeutral);
    else if (natureMod > 0)
        txtPtr = StringCopy(dst, sTextNatureUp);
    else
        txtPtr = StringCopy(dst, sTextNatureDown);

    ConvertIntToDecimalStringN(txtPtr, stat, STR_CONV_MODE_RIGHT_ALIGN, n);
    DynamicPlaceholderTextUtil_SetPlaceholderPtr(strId, dst);
}
This function checks the nature modification and adds the corresponding colors. The list of colors can be found in charmap.txt and the constants can be modified as you wish. Then, ConvertIntToDecimalStringN is called to convert the stat into text. This function also leaves the color modifier from before intact. Finally, a placeholder is set using DynamicPlaceholderTextUtil_SetPlaceholderPtr.

We now need to update the other functions that buffer the stats to use our new function. This will be done in the next step.