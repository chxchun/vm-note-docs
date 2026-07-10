# PHP验证码（图片）生成code

```php
/**
 * 生成验证码类，require ext-gd
 * @author Administrator
 *
 */
class ValidateCode
{
    private $charset = '01234abcdefghASDFGHJKLPOIUYTREN56789ijklmnopqrstuvwxyz'; //随机因子
    private $codeLen = 4; //验证码长度
    private $code = ''; //验证码
    private $img = null; //验证图片
    private $width = 60; //图片宽度
    private $height = 30; //图片高度
    private $fontsize = 30; //验证码字体大小

    public function __construct($charset = '', $width = 60, $height = 30, $fontsize = 30)
    {
        $this->width = $width;
        $this->height = $height;
        $this->fontsize = $fontsize;
        $this->charset = $charset ?: $this->charset;
    }

    /**
     * 生成图片
     */
    private function createImage()
    {
        $this->img = imagecreatetruecolor($this->width, $this->height);
        $_imgcolor = imagecolorallocate($this->img, mt_rand(157, 255), mt_rand(157, 255), mt_rand(157, 255));
        imagefilledrectangle($this->img, 0, $this->height, $this->width, 0, $_imgcolor);

    }

    /**
     * 生成随机验证码
     */
    private function createCode()
    {
        $_charsetLen = strlen($this->charset) - 1;
        for ($i = 0; $i < $this->codeLen; $i++) {
            $this->code .= $this->charset[mt_rand(0, $_charsetLen)];
        }
    }

    /**
     * 生成干扰元素,线条、雪花
     */

    private function createDisturb()
    {
        //线条
        for ($i = 0; $i < 4; $i++) {
            $_color = imagecolorallocate($this->img, mt_rand(0, 156), mt_rand(0, 156), mt_rand(0, 156));
            imageline($this->img, mt_rand(0, $this->width), mt_rand(0, $this->height), mt_rand(0, $this->width), mt_rand(0, $this->height), $_color);
        }

        //雪花
        for ($i = 0; $i < 20; $i++) {
            $_color = imagecolorallocate($this->img, mt_rand(200, 255), mt_rand(200, 255), mt_rand(200, 255));
            imagestring($this->img, mt_rand(1, 5), mt_rand(0, $this->width), mt_rand(0, $this->height), '*', $_color);
        }
    }

    /**
     * 验证码设置到图片上
     */
    private function setFont()
    {
        $_x = $this->width / $this->codeLen;
        for ($i = 0; $i < $this->codeLen; $i++) {
            $_color = imagecolorallocate($this->img, mt_rand(0, 156), mt_rand(0, 156), mt_rand(0, 156));
            imagestring($this->img, $this->fontsize, $_x * $i + mt_rand(1, 5), $this->height / 2.5, $this->code[$i], $_color);
        }
    }

    /**
     * 执行
     */
    private function doImg()
    {
        $this->createImage();
        $this->createDisturb();
        $this->createCode();
        $this->setFont();
    }

    /**
     * 执行并输出图片
     *
     */
    public function outPutCode()
    {
        header("Cache-Control: no-cache");
        header("Pragma: no-cache");
        header('Content-type:image/png');
        $this->doImg();
        imagepng($this->img);
        imagedestroy($this->img);
    }

    /**
     * 输出png图片 base64
     * @return string
     */
    public function outPutBase64()
    {
        $this->doImg();
        ob_start();
        imagepng($this->img);
        $imageData = ob_get_contents();
        ob_end_clean();

        imagedestroy($this->img);

        return 'data:image/png;base64,' . base64_encode($imageData);
    }

    /**
     * 得到验证码
     * @return string 验证码
     */
    public function getCode()
    {
        return strtolower($this->code);
    }
}

```
