# 136.只出现一次的数字
给你一个 非空 整数数组 nums ，除了某个元素只出现一次以外，其余每个元素均出现两次。找出那个只出现了一次的元素。你必须设计并实现线性时间复杂度的算法来解决此问题，且该算法只使用常量额外空间。
```
class Solution {
    public int singleNumber(int[] nums) {
        Map<Integer, Integer> map = new HashMap<>();
        /*把nums数组中的数字存到hashMap中，把个数不同的数字分类，找出只有一个的数字*/
        for (Integer i : nums) {
            Integer count = map.get(i);//如果map没有该值返回null
            count = count == null ? 1 : ++count;
            map.put(i, count);
        }
        /*从哈希表中找出单个的数字*/
        for (Integer i : map.keySet()) {
            Integer count = map.get(i);
            if (count == 1) {
                return i;
            }
        }
        return -1; // can't find it.
    }
}```