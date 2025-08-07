<template>
  <div class="menu-burger">
    <input type="checkbox" id="burger-toggle" class="burger-toggle" />
    <label for="burger-toggle" class="burger-icon">
      <span></span>
      <span></span>
      <span></span>
    </label>
    <a href="#" class="nav__link_3"><img src="/icons/cart.svg" alt="cart" /></a>
    <div class="burger-menu">
      <ul>
        <li><a href="#">Репродукции</a></li>
        <li><a href="#">Новинки</a></li>
        <li><a href="#">О нас</a></li>
      </ul>
    </div>
  </div>
</template>
<style lang="scss">
.burger-icon {
  width: 21px;
  height: 17px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  cursor: pointer;
  z-index: 2;
  span {
    background-color: var(--dark-gray);
    height: 3px;
    border-radius: 2px;
    transition: all 0.3s ease;
  }
}

.burger-toggle:checked + .burger-icon {
  span:nth-child(1) {
    transform: rotate(45deg) translate(5px, 5px);
  }
  span:nth-child(2) {
    opacity: 0;
  }
  span:nth-child(3) {
    transform: rotate(-45deg) translate(5px, -5px);
  }
}
.burger-menu {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  padding-left: 15px;
  background-color: var(--light-green);

  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease;

  ul {
    list-style: none;
    padding: 0;
    margin: 0;
    padding-top: 15px;

    li {
      margin-bottom: 50px;

      a {
        text-decoration: none;
        color: var(--dark-gray);
        font-size: 1.1rem;
      }
    }
  }
}

.burger-toggle:checked ~ .burger-menu {
  max-height: 245px;
}

.menu-burger {
  display: flex;
  width: 100%;
  justify-content: space-between;
  align-items: center;
  .nav__link_3 {
    display: block;
  }
  .burger-toggle:checked ~ .nav__link_3 {
    display: none;
  }
}
</style>
