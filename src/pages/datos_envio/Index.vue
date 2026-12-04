<template>
  <q-page class="sin-padding-margin">
    <section class="q-pa-md">
      <div class="nota-uso q-mb-md row no-wrap items-start">
        <div class="nota-uso-texto">
          <strong>📌 Nota rápida de uso:</strong><br />
          Estos son los datos exactos que debes colocar en la sección de envío
          (Shipping / Checkout) al realizar tus compras online, o en la guía de
          transporte si envías carga directamente a nuestro almacén. Asegúrate
          de copiarlos tal cual para evitar retrasos o extravíos.
        </div>
      </div>
      <div class="column q-gutter-y-sm">
        <q-card
          v-for="(field, index) in shippingFields"
          :key="index"
          v-ripple
          clickable
          @click="copyValue(field.value)"
          class="q-px-md q-py-sm my-font-regular row items-center justify-between cursor-pointer shipping-item-card"
        >
          <div class="col column q-pr-sm">
            <span class="shipping-item-label">{{ field.label }}</span>
            <span class="shipping-item-value">{{ field.value }}</span>
          </div>
          <q-btn
            @click.stop="copyValue(field.value)"
            icon="content_copy"
            flat
            round
            dense
            color="secondary"
          />
        </q-card>
      </div>

      <div class="text-center q-mt-md shipping-helper-text">
        Toca cada dato individualmente para copiarlo al portapapeles
      </div>
    </section>
  </q-page>
</template>

<script>
import { mapGetters } from "vuex";

export default {
  name: "DatosEnvioPage",
  data() {
    return {
      form: {
        codname: ""
      }
    };
  },
  computed: {
    shippingFields() {
      return [
        { label: "Nombre / First name", value: this.form.codname },
        { label: "Apellido / Last name", value: "VZLACARGO" },
        { label: "Dirección / Address", value: "11017 NW 122ND ST #17" },
        { label: "Ciudad / City", value: "MEDLEY" },
        { label: "Estado / State", value: "FLORIDA" },
        { label: "Código postal / Zip code", value: "33178" }
      ];
    }
  },
  mounted() {
    this.getUserInfo();
  },
  methods: {
    ...mapGetters("generals", ["UserInfo"]),
    async getUserInfo() {
      this.$q.loading.show();
      const userInfo = this.UserInfo();
      const { result } = await this.$api.get(
        "edit-user/client?usuario_id=" + userInfo.user.usuario_id
      );
      this.$q.loading.hide();

      if (result) {
        this.form.codname = result.nombres + result.cod_usuario;
      }
    },
    copyValue(value) {
      if (!value) return;

      const el = document.createElement("textarea");
      el.value = value;
      document.body.appendChild(el);
      el.select();
      try {
        document.execCommand("copy");
        this.$q.notify({
          message: `¡Copiado: ${value}!`,
          color: "grey-9",
          textColor: "white",
          position: "bottom",
          timeout: 2000
        });
      } catch (err) {
        this.$q.notify("Failed to copy shipping details");
        console.log("Something went wrong", err);
      }
      document.body.removeChild(el);
    }
  }
};
</script>

<style scoped lang="scss">
.shipping-item-card {
  box-shadow: 0px 0px 5px 0px #0000001f;
  border-radius: 8px;
}

.shipping-item-label {
  font-size: 12px;
  color: #555555;
  line-height: 1.3;
}

.shipping-item-value {
  font-size: 16px;
  color: #111111;
  line-height: 1.4;
}

.shipping-helper-text {
  font-family: "myFontRegular", sans-serif;
  font-size: 12px;
  color: #444444;
}

.nota-uso {
  background-color: #fcf4d0;
  border-radius: 10px;
  padding: 10px 12px;
  color: #7f6626;
}

.nota-uso-icono {
  color: #7f6626;
  flex-shrink: 0;
}

.nota-uso-texto {
  font-family: "myFontRegular", sans-serif;
  font-size: 13px;
  line-height: 1.4;
  color: #7f6626;

  strong {
    font-family: "customfont", sans-serif;
    font-weight: bold;
  }
}
</style>
