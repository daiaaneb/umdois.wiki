<!DOCTYPE HTML>
<html>
	<head>
		<title>Um dois beer</title>
		<link href="css/bootstrap.css" rel='stylesheet' type='text/css' />
			<script src="js/jquery.min.js"></script>
				<link href="css/style.css" rel='stylesheet' type='text/css' />
   		
		<script type="text/javascript" src="js/move-top.js"></script>
		<script type="text/javascript" src="js/easing.js"></script>
		<script type="text/javascript">
			jQuery(document).ready(function($) {
				$(".scroll").click(function(event){		
					event.preventDefault();
					$('html,body').animate({scrollTop:$(this.hash).offset().top},1000);
				});
			});
		</script>
		
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<script type="application/x-javascript"> addEventListener("load", function() { setTimeout(hideURLbar, 0); }, false); function hideURLbar(){ window.scrollTo(0,1); } </script>
		</script>
		
		<link href='http://fonts.googleapis.com/css?family=Lato:100,300,400,700,900,100italic,300italic,400italic,700italic,900italic' rel='stylesheet' type='text/css'>
		
		<script>
			$(function() {
				var pull 		= $('#pull');
					menu 		= $('nav ul');
					menuHeight	= menu.height();
				$(pull).on('click', function(e) {
					e.preventDefault();
					menu.slideToggle();
				});
				$(window).resize(function(){
	        		var w = $(window).width();
	        		if(w > 320 && menu.is(':hidden')) {
	        			menu.removeAttr('style');
	        		}
	    		});
			});
		</script>
	
	</head>
	<body>
				<div class="container">
			
			<div class="top-header">
				<div class="logo">
					<a href="index.html"><img src="images/logo.png" title="barndlogo" /></a>
				</div>
				<div class="top-header-info">
					<div class="top-contact-info"><div></div>
						<ul class="unstyled-list list-inline">
							<li><span class="phone"> </span>(49)98841-3334</li>
							<li><span class="mail"> </span><a href="#">daiane@umdoisbeer.com.br</a></li>
							<div class="clearfix"> </div>
						</ul>
					</div>
					<div class="cart-details">
						<div class="add-to-cart">
							<ul class="unstyled-list list-inline">
								<li><span class="cart"> </span>
									<ul class="cart-sub">
										<li><p>0 Products</p></li>
									</ul>
								</li>
							</ul>
						</div>
						<div class="login-rigister">
							<ul class="unstyled-list list-inline">
								<li><a class="login" href="#">Login</a></li>
								<li><a class="rigister" href="#">REGISTRAR <span> </span></a></li>
								<div class="clearfix"> </div>
							</ul>
						</div>
						<div class="clearfix"> </div>
					</div>
				</div>
				<div class="clearfix"> </div>
			</div>
			
			<div class="top-header-nav"> 
			
			 <nav class="top-nav main-menu">
					<ul class="top-nav">
						<li><a href="products.html">Produtos </a><span> </span></li>
						<li><a href="products.html">Assinaturas</a><span> </span></li>
						<li><a href="products.html">SERVIÇOS</a><span> </span></li>
						<li><a href="products.html">Curiosidades</a><span> </span></li>
						<li><a href="products.html">Sobre Nós</a></li>
						<div class="clearfix"> </div>
					</ul>
					<a href="#" id="pull"n.png><img src="images/nav-ico" title="menu" /></a>
			  </nav>
			  
			  <div class="top-header-search-box">
			  	<form>
			  		<input type="text" placeholder="Busque" required / maxlength="22">
			  		<input type="submit" value=" " >
			  	</form>
			  </div>
			
						<div class="clearfix"> </div>
			</div>
		</div>
			
			<script src="js/responsiveslides.min.js"></script>
			 <script>
			    // You can also use "$(window).load(function() {"
			    $(function () {
			      // Slideshow 4
			      $("#slider4").responsiveSlides({
			        auto: true,
			        pager: true,
			        nav: true,
			        speed: 500,
			        namespace: "callbacks",
			        before: function () {
			          $('.events').append("<li>before event fired.</li>");
			        },
			        after: function () {
			          $('.events').append("<li>after event fired.</li>");
			        }
			      });
			
			    });
			  </script>
			<!----//End-slider-script---->
			<!-- Slideshow 4 -->
			    <div  id="top" class="callbacks_container">
			      <ul class="rslides" id="slider4">
			        <li>
			          <img src="images/slide1.png" alt="">
			          <div class="caption">
			          	<div class="slide-text-info">
			          		<h1>Experimente</h1>
			          		<label>Refresque-se</label>
			          		<a class="slide-btn" href="#"><span>R$50.00</span> <small>Frete Grátis</small><label> </label></a>
			          	</div>
			          </div>
			        </li>
			        <li>
			          <img src="images/slide2.png" alt="">
			          <div class="caption">
			          	<div class="slide-text-info">
			          		<h1>Chopp Artesanal</h1>
			          		<label>Dreen Beer</label>
			          		<a class="slide-btn" href="#"><span>R$10,00</span> <small>Peça agora!</small><label> </label></a>
			          	</div>
			          </div>
			        </li>
			        <li>
			          <img src="images/slide1.png" alt="">
			           <div class="caption">
			           	<div class="slide-text-info">
			          		<h1>Experimente</h1>
			          		<label>Sempre!</label>
			          		<a class="slide-btn" href="#"><span>R$50.00</span> <small>Frete Grátis</small><label> </label></a>
			          	</div>
			          </div>
			        </li>
			      </ul>
			    </div>
			    <div class="clearfix"> </div>
					<div class="content">
					<div class="container">
				
				<div class="top-row">
					<div class="col-xs-4">
						<div class="top-row-col1 text-center">
							<h2>Cervejas</h2>
							<img class="r-img text-center" src="images/img-w.png" title="name" />
							<span><img src="images/obj1.png" title="name" /></span>
							<h4>TOTAL</h4>
							<label>99 Produtos</label>
							<a class="r-list-w" href="single-page.html"><img src="images/list-icon.png" title="list" /></a>
						</div>
					</div>
					<div class="col-xs-4">
						<div class="top-row-col1 text-center">
							<h2>Drinks</h2>
							<img class="r-img text-center" src="images/man-r-img.png" title="name" />
							<span><img src="images/obj2.png" title="name" /></span>
							<h4>TOTAL</h4>
							<label>32 Produtos</label>
							<a class="r-list-w" href="single-page.html"><img src="images/list-icon.png" title="list" /></a>
						</div>
					</div>
					<div class="col-xs-4">
						<div class="top-row-col1 text-center">
							<h2>Chopp's</h2>
							<img class="r-img text-center" src="images/chopp.png" title="name" />
							<span><img src="images/obj3.png" title="name" /></span>
							<h4>TOTAL</h4>
							<label>60 Produtos</label>
							<a class="r-list-w" href="single-page.html"><img src="images/list-icon.png" title="list" /></a>
						</div>
					</div>
					<vdi class="clearfix"> </div>
				</div>
				<div class="container"> 
				<div class="special-products">
					<div class="s-products-head">
						<div class="s-products-head-left">
							<h3>PRODUTOS <span>ESPECIAIS</span></h3>
						</div>
						<div class="s-products-head-right">
							<a href="products.html"><span> </span>veja todos os produtos</a>
						</div>
						<div class="clearfix"> </div>
					</div>
						<div class="special-products-grids">
						<div class="col-md-3 special-products-grid text-center">
							<a class="brand-name" href="single-page.html"></a>
							<a class="product-here" href="single-page.html"><img src="images/b7.png" title="product-name" /></a>
							<h4><a href="single-page.html">Ballantines</a></h4>
							<a class="product-btn" href="single-page.html"><span>R$ 40,00</span><small>Adicione ao carrinho</small><label> </label><a>	
						</div>
						
						<div class="special-products-grids">
						<div class="col-md-3 special-products-grid text-center">
							<a class="brand-name" href="single-page.html"></a>
							<a class="product-here" href="single-page.html"><img src="images/b5.png" title="product-name" /></a>
							<h4><a href="single-page.html">Combo Elements</a></h4>
							<a class="product-btn" href="single-page.html"><span>R$ 40,00</span><small>Adicione ao carrinho</small><label> </label></a>	
						</div>

						<div class="special-products-grids">
						<div class="col-md-3 special-products-grid text-center">
							<a class="brand-name" href="single-page.html"></a>
							<a class="product-here" href="single-page.html"><img src="images/b4.png" title="product-name" /></a>
							<h4><a href="single-page.html">Bohemia Combo</a></h4>
							<a class="product-btn" href="single-page.html"><span>R$ 38,00</span><small>Adicione ao carrinho</small><label> </label></a>	
						</div>

						<div class="special-products-grids">
						<div class="col-md-3 special-products-grid text-center">
							<a class="brand-name" href="single-page.html"></a>
							<a class="product-here" href="single-page.html"><img src="images/b2.png" title="product-name" /></a>
							<h4><a href="single-page.html">Pale Ale</a></h4>
							<a class="product-btn" href="single-page.html"><span>R$ 13,00</span><small>Adicione ao carrinho</small><label> </label></a>	
						</div>
						
						<div class="special-products-grids">
						<div class="col-md-3 special-products-grid text-center">
							<a class="brand-name" href="single-page.html"></a>
							<a class="product-here" href="single-page.html"><img src="images/b3.png" title="product-name" /></a>
							<h4><a href="single-page.html">Pale Ale</a></h4>
							<a class="product-btn" href="single-page.html"><span>R$ 13,00</span><small>Adicione ao carrinho</small><label> </label></a>	
						</div>
	
						
						<div class="special-products-grids">
						<div class="col-md-3 special-products-grid text-center">
							<a class="brand-name" href="single-page.html"></a>
							<a class="product-here" href="single-page.html"><img src="images/b7.png" title="product-name" /></a>
							<h4><a href="single-page.html">Pale Ale</a></h4>
							<a class="product-btn" href="single-page.html"><span>R$ 13,00</span><small>Adicione ao carrinho</small><label> </label></a>	
						</div>


						
						<div class="clearfix"> </div>
					</div>
			    </div>
				</div>
			
			<div class="footer">
				<div class="container">
					<div class="col-md-3 footer-logo">
						<a href="index.html"><img src="images/flogo.png" title="brand-logo" /></a>
					</div><div></div>
					<div class="col-md-7 footer-links">
						<ul class="unstyled-list list-inline">
							<li><a href="#"> Inicio</a> <span> </span></li>
							<li><a href="#"> Termos e Condições</a> <span> </span></li>
							<li><a href="#"> Pagamento Seguro</a> <span> </span></li>
							<li><a href="#"> Contate-nos</a> <span> </span></li>
							<div class="clearfix"> </div>
						</ul>
					</div>
					<div class="col-md-2 footer-social">
						<ul class="unstyled-list list-inline">
							<li><a class="pin" href="#"><span> </span></a></li>
							<li><a class="twitter" href="#"><span> </span></a></li>
							<li><a class="facebook" href="#"><span> </span></a></li>
							<div class="clearfix"> </div>
						</ul>
					</div>
					<div class="clearfix"> </div>
				</div>
			 </div>
			 <div class="clearfix"> </div>
		
					<div class="copy-right">
						<div class="container">
							<p>Template desenvolvido por <a href="http://w3layouts.com/"> Daiane permissão de licença Creative Commons </a></p>
							<script type="text/javascript">
									$(document).ready(function() {
										/*
										var defaults = {
								  			containerID: 'toTop', // fading element id
											containerHoverID: 'toTopHover', // fading element hover id
											scrollSpeed: 1200,
											easingType: 'linear' 
								 		};
										*/
										
										$().UItoTop({ easingType: 'easeOutQuart' });
										});
								</script>
							<a href="#" id="toTop" style="display: block;"> <span id="toTopHover" style="opacity: 1;"> </span></a>
						</div>
					</div>
				</div>
			</body>
</html>

