  useEffect(() => {
    window.onscroll = function () { scrollFunction() };
    function scrollFunction() {
      if (document.documentElement.scrollTop > 50) {
        var NavMenu = document.getElementById("nav-menu");
        NavMenu.style.height = '80px';
        document.getElementById("logo").style.width = '190px'
      }
      else {
        var NavMenu = document.getElementById("nav-menu");
        NavMenu.style.height = '110px';
        document.getElementById("logo").style.width = '220px'
      }
    }
  }, [])
