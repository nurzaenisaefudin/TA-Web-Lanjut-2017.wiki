<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html xmlns="http://www.w3.org/1999/xhtml">

<!-- Mirrored from keanggotaan.pnri.go.id/login.aspx by HTTrack Website Copier/3.x [XR&CO'2014], Wed, 08 Mar 2017 13:57:06 GMT -->
<!-- Added by HTTrack --><meta http-equiv="content-type" content="text/html;charset=utf-8" /><!-- /Added by HTTrack -->
<head id="Head1"><title>
	Keanggotaan Online - Welcome
</title><link rel="stylesheet" href="css/login.css" type="text/css" /><link rel="stylesheet" href="css/colorbox.css" type="text/css" /><link rel="stylesheet" href="css/styleslog.css" type="text/css" /><link href="css/template/jquery-ui-1.8.16.custom.html" rel="stylesheet" type="text/css" />
    

    <script type="text/javascript" src="js/jquery/jquery.js"></script>
    <script src="js/jquery/jquery-ui-1.8.16.custom.min.js" type="text/javascript"></script>
    <script src="js/jquery/jquery.dataTables.min.js" type="text/javascript"></script> 
    <script src="js/jquery/password_strength_plugin.js" type="text/javascript"></script> 
    <script src="js/jquery/jquery.colorbox.js"></script>
    <script src="js/jquery/jquery.balloon.html"></script>
    <script type="text/javascript">
        $(function () {
            LoadPage = function (name) {
                $.ajax({ url: name + '.aspx', type: "POST", dataType: 'html',
                    success: function (data) {
                        $("#formdialog").html("" + data + "");
                        $.colorbox({ iframe: true, href: name + '.aspx', width: "1060px", height: "90%", overlayClose: false });
                    }
                });
            };

            GoToPage = function (name) {
                window.location = name + '.aspx';
            };

            NgaptchaText = function () {
                $.ajax({
                    url: 'tools/captchatext.aspx',
                    type: "POST", dataType: 'html',
                    success: function (data) {

                        $('#CaptchaTemp').val(data);
                        //                        alert("" + data + "")
                    }
                });
            };

            Ngaptcha = function () {
                $.ajax({
                    url: 'tools/captcha.aspx',
                    type: "POST", dataType: 'html',
                    success: function (data) {
                        $("#CaptchaDiv").html(data);
                    }
                });
            };


        });

        $(document).ready(function () {
            NgaptchaText();
            //            $('#BtTes').click(function () {
            //                NgaptchaText();
            //            });
            Ngaptcha();
            $('#TxtUsername').focus(function () {
                $(this).addClass("input_login_glow");
                Ngaptcha(); NgaptchaText();
            });
            $('#TxtUsername').blur(function () {
                $(this).removeClass("input_login_glow");
                $(this).addClass("input_login");
            });
            $('#TxtPass').focus(function () {
                $(this).addClass("input_login_glow");
                $(this).prop('type', 'password');
                this.value = "";
            });

            $('#CaptchaText').focus(function () {
                this.value = "";
            });
            $('#TxtPass').blur(function () {
                $(this).removeClass("input_login_glow");
                $(this).addClass("input_login");
            });

            $(document).bind("contextmenu", function (e) {
                alert("Maaf, klik kanan dinon-aktifkan.");
                return false;
            });

        });
    </script>
</head>
<body>
    <div id='content' align="center">
	<div style="display:none;">
        <div id='formdialog'>
		</div>
	</div>
        <div style="position:relative;top:10px;display:block;height:510px;width:850px;border:0px solid red;" align="center">
                <div style="position:relative;float:left;border:0px solid green;width:432px;top:100px;background:url('css/images/bg_loginonline.png') no-repeat;min-height:375px;">
                    <img src="css/images/bg_logintitle.png" />
                    <span id="lbNamaPerpus" style="color:White;font-size:15px;font-weight:bold;position:relative;top:0px;text-shadow: 0 2px 1px #222;">PERPUSTAKAAN NASIONAL RI</span>        
                </div>
    	        <div style="position:relative;display:block;width:401px;height:430px;border:0px solid red;top:15px;float:right;">
                    <div align="center" style="padding-top:15px;font-size:9pt;position:absolute;
                        display:block;background:url('css/images/bt_ver.png');width:38px;height:88px;
                        top:220px;float:right;right:-37px;">
                        <span class="vert">Login Form</span>
                    </div>
                    <div style="position:relative;display:block;padding:10px;width:320px;background:rgba(255, 255, 255, 0.1);top:115px;float:right;right:0px;">
                    <form method="post" action="http://keanggotaan.pnri.go.id/login.aspx" id="formLogin">
<div class="aspNetHidden">
<input type="hidden" name="__LASTFOCUS" id="__LASTFOCUS" value="" />
<input type="hidden" name="__EVENTTARGET" id="__EVENTTARGET" value="" />
<input type="hidden" name="__EVENTARGUMENT" id="__EVENTARGUMENT" value="" />
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value="/wEPDwUKMTE1MDQ1OTY0MQ9kFgQCAw8PFgIeBFRleHQFGFBFUlBVU1RBS0FBTiBOQVNJT05BTCBSSWRkAgcPDxYCHwAFGFBlcnB1c3Rha2FhbiBOYXNpb25hbCBSSWRkZPJjq+IwNw7A1xZ21XKwa70r46Ww5H9xFDdxPLp7GRO4" />
</div>

<script type="text/javascript">
//<![CDATA[
var theForm = document.forms['formLogin'];
if (!theForm) {
    theForm = document.formLogin;
}
function __doPostBack(eventTarget, eventArgument) {
    if (!theForm.onsubmit || (theForm.onsubmit() != false)) {
        theForm.__EVENTTARGET.value = eventTarget;
        theForm.__EVENTARGUMENT.value = eventArgument;
        theForm.submit();
    }
}
//]]>
</script>


<script src="WebResourcea328.js?d=y5wjFLim2RkMPn9xSZaY42VmcRf-XurjeXz7-Ij8cOhlnWiqPsJv886kR8reDFwbDmnW3ZVYGPrW_CwaeEJgnIexwQaq7Il3Ti47fhw_huo1&amp;t=635793270349294682" type="text/javascript"></script>


<script src="WebResourcea8f6.js?d=udsXXIBA4pL0qal9c25lDJj6tKdKYzxiqry7dtfn07Hr1WpG1Fn_eS20sVXQbBDTv8-qr3PWJ3ToD8xGK4TcX0rbeQa0WYEDitKXukGSIB01&amp;t=635793270349294682" type="text/javascript"></script>
<div class="aspNetHidden">

	<input type="hidden" name="__VIEWSTATEGENERATOR" id="__VIEWSTATEGENERATOR" value="C2EE9ABB" />
	<input type="hidden" name="__EVENTVALIDATION" id="__EVENTVALIDATION" value="/wEdAAVfuooBoI776Es+bEjXer4s6026hXBJ3P+S1jhpTfHVeyRUZ9UiTbgc03l5a/zMwdlfbCO3IK5O3m9xRr2ia9PI18CJcBg5s2PvJbdo3Zxel+k7DJiv6s9Qk3dZv2C5Ce2Xcz0a9VFjtMknNjEI6MG2" />
</div>
                    
                    <table border="0" style="font-size:10pt;color:#fff;">
                        <tr>
                            <td>No Anggota</td>
                            <td align="right">
                                <input name="TxtUsername" type="text" id="TxtUsername" class="input_login" size="14" />
                            </td>
                        </tr>
                        <tr>
                            <td>Password</td>
                            <td align="right">
                                <input name="TxtPass" type="password" id="TxtPass" class="input_login" size="14" />
                            </td>
                        </tr>
                        <tr>
                            <td colspan='2' style='height:10px !important;'>&nbsp;</td>
                        </tr>
                        <tr>
                            <td colspan='2' align="right">
                            <div id="CaptchaField">
                                <span id='CaptchaDiv' style="background:white;padding:0 0 0 0;border:0px solid red;top:3px;left:2px;position:relative;"></span>
                                <input type="button" id="BtrefreshCaptcha" value="" onclick="Ngaptcha();NgaptchaText();return false;" class='RefreshCaptcha' />
                            </div>
                            <input name="CaptchaText" type="text" id="CaptchaText" size="20" value="Ketikkan ulang angka disamping." style="width:170px !Important;" class="input_login" />
                            </td>
                        </tr>
                        <tr>
                            <td align="right" colspan="2">
                            
                            <input type="button" name="BtLogin" value="Masuk" onclick="javascript:__doPostBack(&#39;BtLogin&#39;,&#39;&#39;)" id="BtLogin" class="button_login" />
                            </td>
                        </tr>
                        <tr>
                            <td colspan="2" style="padding-top:5px;">
                                <img src="css/images/bg_line.png" />
                            </td>
                        </tr>
                            <tr>
                            <td align="right" colspan="2">
                                
                                <input type="button" id="bt_daftar" value="Daftar" class="bt_yellow" onclick="GoToPage('daftarpetunjuk');return false;" />
                                <input type="button" id="bt_lupa_acc" value="Lupa User / Pass" class="bt_yellow2" title="" onclick="LoadPage('LupaPassword');return false;" />
                                </td>
                            </tr>
                        </tr>
                    </table>
                    

<script type="text/javascript">
//<![CDATA[
WebForm_AutoFocus('TxtUsername');//]]>
</script>
</form>
                    </div>
                </div>
                <br style="clear:both;" />
            </div>
        <div id="footer">
            <span id="lbNamaPerpusFooter" class="perpus" style="font-weight:bold;">Perpustakaan Nasional RI</span>
            
        </div>
    </div>
</body>

</html>

keanggotaan.pnri.go.id/login.aspx
